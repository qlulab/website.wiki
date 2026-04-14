## Pavlovia 
### [Cloudflare Turnstile CAPTCHA Setup](Cloudflare-Turnstile-CAPTCHA-Setup)

## Pavlovia
### Cloudflare Turnstile CAPTCHA Setup

> This guide will explain how to add Cloudflare Turnstile bot detection to a jsPsych experiment.

---

#### How It Works

Turnstile has three  parts:

1. **Cloudflare Dashboard**: Where you register and get a Site Key (goes in your HTML)
2. **Cloudflare Worker**: A small server script that uses a Secret Key to verify the participant's token
3. **Your experiment HTML**: Embeds the Turnstile widget so participants must pass verification before continuing

Here's the flow:

```
Participant opens the experiment page
    ↓
Page displays the Turnstile widget (uses Site Key)
    ↓
Participant clicks / completes verification → Turnstile returns a token
    ↓
Your page sends the token to your Worker
    ↓
Worker asks Cloudflare using the Secret Key: "Is this token legit?"
    ↓
Cloudflare responds yes/no → Worker relays the result back to the page
    ↓
Verification passed → Experiment continues
```

---

#### Step 1: Create a Cloudflare Account

1. Go to https://dash.cloudflare.com/sign-up
2. Enter your email and password, sign up
3. You'll land on the Cloudflare Dashboard

---

#### Step 2: Create a Turnstile Site Key

1. In the Cloudflare Dashboard, look at the left sidebar
2. Find **Turnstile**, click into it
3. Click **Add Widget**
4. Fill in:
    - **Widget name**: Anything you want, e.g. `Event Segmentation Experiment`
    - **Domain (Add Hostnames)**: The domain where your experiment will be hosted, e.g.:
        - For Pavlovia: `pavlovia.org`
        - For Cloudflare Pages: your Pages domain
        - For local testing: `localhost`
        - You can add multiple domains — click the + button
    - **Widget Mode**: Select **Managed**
5. Click **Create**
6. You'll see two strings — **save both**:
    - **Site Key**: Starts with `0x`, e.g. `0x4AAAAAACx5UQ3ynczjwRk4`
    - **Secret Key**: A longer string

> ⚠️ The **Site Key** is public — it goes in your HTML. Participants can see it. That's fine. ⚠️ The **Secret Key** is private — it only goes in the Worker. Never put it in your HTML!

e.g.,

<img width="800" alt="Site Key example" src="https://github.com/user-attachments/assets/0730e530-d37a-45f4-b1a6-11c3dd27ae10" />
<img width="800" alt="Secret Key example" src="https://github.com/user-attachments/assets/1a418796-bb56-4a3a-8414-b5cf0e3bab96" />

---

#### Step 3: Create a Cloudflare Worker (Verification Server)

A Worker is a small script running on Cloudflare's servers that verifies tokens on your behalf.

##### 3.1 Go to the Workers Page

1. Back on the Cloudflare Dashboard
2. In the left sidebar, find **Workers & Pages**, click into it
3. Click **Create application**
4. Select **Start with Hello World!**
5. Give your Worker a name, e.g. `turnstile-verify` (this name appears in the URL)
6. Click **Deploy**

##### 3.2 Edit the Worker Code

1. After deploying, click **Edit code**
2. Delete all the default code in the editor and replace it with this:

```javascript
export default {
  async fetch(request, env) {

    if (request.method === "OPTIONS") {
      return new Response(null, {
        headers: {
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Methods": "POST, OPTIONS",
          "Access-Control-Allow-Headers": "Content-Type",
        },
      });
    }

    if (request.method !== "POST") {
      return new Response("Method not allowed", { status: 405 });
    }

    try {
      const body = await request.json();
      const token = body.token;

      if (!token) {
        return new Response(
          JSON.stringify({ success: false, error: "No token provided" }),
          {
            headers: {
              "Content-Type": "application/json",
              "Access-Control-Allow-Origin": "*",
            },
          }
        );
      }

      const verifyResponse = await fetch(
        "https://challenges.cloudflare.com/turnstile/v0/siteverify",
        {
          method: "POST",
          headers: { "Content-Type": "application/x-www-form-urlencoded" },
          body: new URLSearchParams({
            secret: env.TURNSTILE_SECRET,
            response: token,
            remoteip: request.headers.get("CF-Connecting-IP"),
          }),
        }
      );

      const result = await verifyResponse.json();

      return new Response(
        JSON.stringify({ success: result.success }),
        {
          headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
          },
        }
      );
    } catch (err) {
      return new Response(
        JSON.stringify({ success: false, error: "Server error" }),
        {
          status: 500,
          headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
          },
        }
      );
    }
  },
};
```

3. Click **Save and deploy** (top right)

##### 3.3 Set the Secret Key as an Environment Variable

The code references `env.TURNSTILE_SECRET` — you need to store your Secret Key there:

1. Go back to Workers & Pages, click your Worker name → **Settings**
2. Find **Variables and Secrets**
3. Click **Add**
4. Fill in:
    - **Variable name**: `TURNSTILE_SECRET` (must match the code exactly — this is a name you defined in the Worker code above)
    - **Value**: Paste the Secret Key you got in Step 2
5. Set the type to **Secret** (encrypted storage)
6. Click **Save and deploy**

##### 3.4 Note Your Worker URL

Your Worker URL follows this format:

```
https://your-worker-name.your-cloudflare-username.workers.dev
```
This URL is what you'll put in your HTML as `TURNSTILE_WORKER_URL`.

For example:

`const TURNSTILE_WORKER_URL = 'https://ancient-dream-cfc2.lyixuan222.workers.dev';`

---

#### Step 4: Add Turnstile to Experiment HTML

> This step embeds the Turnstile verification into your jsPsych experiment.

##### A Typical HTML File Structure

A jsPsych experiment HTML roughly looks like this (simplified):

```html
<!DOCTYPE html>
<html>
<head>
    <!-- ===== Zone A: Script and stylesheet imports ===== -->
    <script src="jspsych core library"></script>
    <link href="jspsych stylesheet">
    <script src="plugins"></script>

    <style>
        /* ===== Zone B: CSS styles ===== */
    </style>
</head>
<body></body>
<script>

    // ===== Zone C: Configuration variables =====
    const VIDEO_PART1 = 'xxx.mp4';
    // ...

    // ===== Zone D: Utility functions =====
    // various functions

    // ===== Zone E: Experiment timeline =====
    var timeline = [];
    timeline.push(step1);   // e.g. welcome page
    timeline.push(step2);   // e.g. preload
    timeline.push(step3);   // e.g. volume calibration
    // ...
    timeline.push(lastStep); // end screen

    // ===== Zone F: Run the experiment =====
    jsPsych.run(timeline);

</script>
</html>
```

You need to add something in **4 zones**.

---

##### 4.1 Zone A: Import the Turnstile Script

**What to do**: Open your HTML file in VS Code, find the `<script>` tags inside `<head>`, and add this line at the end of them:

```html
<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>
```

**After adding it** (new line marked with ←):

```html
<head>
    <script src="https://unpkg.com/jspsych@8.0.2"></script>
    <link href="https://unpkg.com/jspsych@8.0.2/css/jspsych.css" rel="stylesheet">
    <script src="https://unpkg.com/@jspsych/plugin-html-keyboard-response@2.0.0"></script>
    <script src="https://unpkg.com/@jspsych/plugin-html-button-response@2.0.0"></script>
    <script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>   ← new
    <style>
        ...
```

---

##### 4.2 Zone B: Add CSS Styles

**What to do**: Find the area between `<style>` and `</style>`, and paste this block **before** `</style>`:

```css
/* Turnstile verification styles */
.turnstile-page { text-align: center; }
.turnstile-page h2 { font-size: 36px; margin-bottom: 20px; color: white; }
.turnstile-page p { font-size: 24px; color: #b3b3b3; margin-bottom: 30px; }
.turnstile-widget { display: flex; justify-content: center; margin-bottom: 20px; }
.turnstile-status { font-size: 22px; margin-top: 20px; min-height: 30px; }
.turnstile-success { color: #4CAF50; }
.turnstile-fail { color: #f44336; }
```

---

##### 4.3 Zone C: Add Configuration Variables

**What to do**: Find the top of your `<script>` where all the `const xxx = ...` lines are, and add these two lines:

```javascript
const TURNSTILE_SITE_KEY = 'your Site Key here';       // ← replace with the Site Key from Step 2
const TURNSTILE_WORKER_URL = 'your Worker URL here';   // ← replace with the Worker URL from Step 3
```

**After adding them**:

```javascript
const VIDEO_PART1 = 'Friends_S01E01a.mp4';
const VIDEO_PART2 = 'Friends_S01E01b.mp4';
const TURNSTILE_SITE_KEY = '0x4AAAAAACx5UQ3ynczjwRk4';                        ← new
const TURNSTILE_WORKER_URL = 'https://turnstile-verify.xxx.workers.dev';       ← new
```

---

##### 4.4 Zone D: Add the Verification Function

**What to do**: Find the space below your config variables and above `var timeline = [];`. If there are already other `function` definitions, put it next to them.

**Paste this entire block as-is**:

```javascript
// ═══════════════════════════════════════════════════
//  Turnstile Verification Function
// ═══════════════════════════════════════════════════

function initTurnstile() {
    var checkInterval = setInterval(function() {
        if (typeof turnstile !== 'undefined' && document.getElementById('turnstile-container')) {
            clearInterval(checkInterval);
            turnstile.render('#turnstile-container', {
                sitekey: TURNSTILE_SITE_KEY,
                theme: 'dark',
                callback: function(token) {
                    var statusEl = document.getElementById('turnstile-status');
                    statusEl.innerHTML = 'Verifying...';
                    statusEl.className = 'turnstile-status';

                    fetch(TURNSTILE_WORKER_URL, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ token: token }),
                    })
                    .then(function(res) { return res.json(); })
                    .then(function(data) {
                        if (data.success) {
                            statusEl.innerHTML = 'Verified! Continuing...';
                            statusEl.className = 'turnstile-status turnstile-success';
                            jsPsych.data.get().push({
                                trial_type: 'turnstile_verification',
                                verified: true,
                                timestamp: new Date().toISOString(),
                            });
                            setTimeout(function() {
                                jsPsych.finishTrial({ turnstile_passed: true });
                            }, 2000);
                        } else {
                            statusEl.innerHTML = 'Verification failed. Please try again.';
                            statusEl.className = 'turnstile-status turnstile-fail';
                            turnstile.reset('#turnstile-container');
                        }
                    })
                    .catch(function(err) {
                        statusEl.innerHTML = 'Network error. Please refresh and try again.';
                        statusEl.className = 'turnstile-status turnstile-fail';
                    });
                },
                'error-callback': function() {
                    var statusEl = document.getElementById('turnstile-status');
                    statusEl.innerHTML = 'Verification error. Please refresh the page.';
                    statusEl.className = 'turnstile-status turnstile-fail';
                }
            });
        }
    }, 300);
}
```

---

##### 4.5 Zone E: Insert the Verification Step into the Timeline

> Each `timeline.push(...)` adds one step. When a participant opens the experiment, they go through these steps in order. All you're doing here is pushing a verification step into that list.

**What to do**: Find the line `var timeline = [];` and paste this right below it (so verification is the very first thing participants see):

```javascript
// Bot detection
timeline.push({
    type: jsPsychHtmlKeyboardResponse,
    stimulus: '<div class="turnstile-page">' +
        '<h2>Welcome to the Experiment</h2>' +
        '<p>Please complete the verification below to continue.</p>' +
        '<div class="turnstile-widget"><div id="turnstile-container"></div></div>' +
        '<div id="turnstile-status" class="turnstile-status"></div>' +
        '</div>',
    choices: "NO_KEYS",
    trial_duration: null,
    response_ends_trial: false,
    on_load: function() { initTurnstile(); },
});
```

**After adding it**:

```javascript
var timeline = [];

// Bot detection                     ← new step
timeline.push({                      ←
    type: jsPsychHtmlKeyboardResponse,
    ...
});

// Preload videos                    ← existing next step
timeline.push({
    type: jsPsychPreload,
    ...
});
```

> 💡 If you want the verification at a different point in the experiment, just move that `timeline.push(...)` block to wherever you need it — the timeline runs in order, so it triggers wherever you place it.

---

##### 4.6 Where It Fits in the Full Timeline

With verification added, the overall timeline looks something like this:

```
var timeline = [];

timeline.push(bot detection);          ← new
timeline.push(preload videos);
timeline.push(volume calibration);
timeline.push(hearing test);
...

jsPsych.run(timeline);
```

---

#### Step 5: Testing

##### Local Testing

```bash
cd your-experiment-folder
python3 -m http.server 8000
```

Open `http://localhost:8000/index.html`

> ⚠️ This only works if you added `localhost` as a domain in Step 2.

##### Pavlovia Testing

1. Push your updated files to Pavlovia:
    ```bash
    cd your-experiment-folder
    git add .
    git commit -m "add turnstile verification"
    git push
    ```
2. Go to Pavlovia and click **Pilot**
3. Open the newly generated link to test

---

## Psychopy
### temp

