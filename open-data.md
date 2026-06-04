# Open-Access Human Datasets for Episodic Memory


---


### 1. ds005531 — Multi-Annotation Narrative Movie Dataset

| | |
|---|---|
| **Publication** | Yamaguchi, H.Q., Koide-Majima, N., Kubo, R., Nakai, T., & Nishimoto, S. (2024+). OpenNeuro ds005531. |
| **Lab** | CiNet / Osaka University (Nishimoto Lab) |
| **Task** | Watched 9 narrative movies/TV episodes (~9 hr) spanning multiple genres: *Breaking Bad*, *The Big Bang Theory*, *The Crown*, *Heroes*, *Suits*, *Dreamgirls*, *Glee*, *The Mentalist*, *GIS* |
| **N** | 6 (dense-sampled) |
| **Modality** | fMRI (BOLD) + functional localizers (visual, auditory, motor, cognitive) + preprocessed derivatives |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 3 / Models: 3 / N: 1 = **14** |
| **Access** | [OpenNeuro ds005531](https://openneuro.org/datasets/ds005531) |
| **License** | Research-only, no re-identification |
| **Why it matters** | GPT-2 latent features (layers 6, 12, 18, 24) extracted from second-by-second narrative annotations, pre-computed voxelwise encoding model accuracies, pycortex visualizations. Uniquely bridges NLP model representations with neural narrative processing. |

---

### 2. Narratives Collection

| | |
|---|---|
| **Publication** | Nastase, S.A., Liu, Y.-F., Hillman, H. et al. (2021). The "Narratives" fMRI dataset for evaluating models of naturalistic language comprehension. *Scientific Data*, *8*, 250. |
| **Lab** | Hasson Lab, Princeton Neuroscience Institute (compiled by Sam Nastase) |
| **Task** | Story listening: 27 naturalistic spoken stories (3–56 min each). Data aggregated from 24 sub-studies across 7 years (2011–2018). |
| **N** | 345 unique subjects, 891 functional scans |
| **Modality** | fMRI (BOLD) + anatomical T1w + auditory stimuli + behavioral comprehension scores |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 2 / Models: 1 / N: 3 = **14** |
| **Access** | [OpenNeuro ds002345](https://openneuro.org/datasets/ds002345) |
| **License** | CC0 (imaging); fair use (audio stimuli) |
| **Why it matters** | Largest narrative fMRI collection. Incorporates the PIEMAN story and other event-segmentation-relevant sub-datasets. Time-stamped audio stimuli enable precise temporal alignment of neural and narrative structure. Benchmark for language/narrative models. |

---

### 3. Sherlock fMRI Dataset

| | |
|---|---|
| **Publication** | Chen, J., Leong, Y.C., Honey, C.J., Yong, C.H., Norman, K.A., & Hasson, U. (2017). Shared memories reveal shared structure in neural activity across individuals. *Nature Neuroscience*, *20*, 115–125. |
| **Lab** | Hasson Lab & Norman Lab, Princeton |
| **Task** | (1) Watch 50-min BBC *Sherlock* episode during fMRI; (2) Immediately verbally recall the entire episode while still in scanner |
| **N** | 17 |
| **Modality** | fMRI (3T, TR=1.5s) + transcribed verbal recall per subject |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 3 / Models: 2 / N: 1 = **14** |
| **Access** | [Princeton DataSpace](https://dataspace.princeton.edu/handle/88435/dsp01nz8062179); preprocessed via [DataLad](https://gin.g-node.org/ljchang/Sherlock) |
| **License** | DUA required; stimulus copyrighted |
| **Why it matters** | Gold-standard for event segmentation. 50+ hand-coded scene/event boundaries, time-locked verbal recall transcripts, semantic vectors (Word2Vec/GloVe) per scene, character/location/event annotations. Canonical dataset for DMN dynamics and narrative memory. Links perception to recall within-subject. |

---

### 4. ds007275 — Semantic Mnemonic Similarity Task (sMST) fMRI

| | |
|---|---|
| **Publication** | Not yet published (regularly updated on OpenNeuro). |
| **Lab** | Unspecified (OpenNeuro mirror) |
| **Task** | Semantic MST: adjective-noun phrase encoding + 2AFC recognition. Exact repeats vs. semantically modified lures using word2vec similarity metrics. |
| **N** | 30–31 (two sessions) |
| **Modality** | High-resolution fMRI + behavioral + anatomical (T1, PD) + hippocampal subfield masks (DG, subiculum) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 3 / Models: 2 / N: 2 = **15** |
| **Access** | [OpenNeuro ds007275](https://openneuro.org/datasets/ds007275); [GitHub](https://github.com/OpenNeuroDatasets/ds007275) |
| **License** | Not stated |
| **Why it matters** | Only open dataset combining high-resolution hippocampal fMRI with trial-by-trial word2vec semantic embeddings. DG and subiculum masks enable subfield-level representational analysis. Directly bridges pattern separation mechanism with semantic representation — core to KV memory framework. |

---

### 5. Huth/deep-fMRI-dataset

| | |
|---|---|
| **Publication** | LeBel, A., Wagner, L., Jain, S. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. *Scientific Data*, *10*, 555. |
| **Lab** | Huth Lab, UT Austin |
| **Task** | 27 complete natural narrative stories (~6 hr total) during 5 separate fMRI sessions per subject |
| **N** | 8 (× 5 repeated sessions each) |
| **Modality** | fMRI (3T) + anatomical T1w |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 3 / Models: 2 / N: 1 = **14** |
| **Access** | [OpenNeuro ds003020](https://openneuro.org/datasets/ds003020); [GitHub](https://github.com/HuthLab/deep-fMRI-dataset) |
| **License** | MIT |
| **Why it matters** | 1000-dimensional semantic feature space (word embeddings) aligned to fMRI time series. Multiple repeated sessions per subject enable within-subject encoding model evaluation. The encoding-model approach is directly relevant to testing KV memory's representational predictions. |

---

### 6. Le Petit Prince Multilingual fMRI Corpus

| | |
|---|---|
| **Publication** | Li, J., Bhattasali, S., Zhang, S. et al. (2022). Le Petit Prince multilingual naturalistic fMRI corpus. *Scientific Data*, *9*, 530. |
| **Lab** | Multi-site: Cornell, U. Georgia, UT Austin, CNRS/NeuroSpin |
| **Task** | Listened to ~90 min of *Le Petit Prince* audiobook in native language (English, French, or Chinese) |
| **N** | 77+ (English: 49, French: 28, Chinese cohort available) |
| **Modality** | fMRI (3T) + structural T1w |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 3 / Models: 1 / N: 3 = **15** |
| **Access** | [OpenNeuro ds003643](https://openneuro.org/datasets/ds003643) |
| **License** | CC0 |
| **Why it matters** | Same narrative content in multiple languages enables cross-linguistic representational comparison. Time-aligned linguistic annotations (syntactic parsing, word embeddings). Tests whether event structure representations are language-invariant — a strong prediction of the KV memory framework. |

---

---

### 7. PEERS — Penn Electrophysiology of Encoding and Retrieval Study

| | |
|---|---|
| **Publication** | Kahana, M.J. et al. (2024). The Penn Electrophysiology of Encoding and Retrieval Study. *Journal of Experimental Psychology: Learning, Memory, and Cognition*, *50*(9), 1421–1443. |
| **Lab** | Computational Memory Lab, University of Pennsylvania (Michael Kahana) |
| **Task** | Delayed free recall of word lists with scalp EEG during both encoding and retrieval. 1M+ word encoding events, ~500K retrieval events. Trial-level serial position, temporal contiguity (lag-CRP), intrusions, semantic similarity. |
| **N** | 300+ participants, 7,000+ testing sessions |
| **Modality** | Scalp EEG (64-channel geodesic sensor net) + behavioral |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 2 / Models: 2 / N: 3 = **15** |
| **Access** | [OpenNeuro ds004395](https://openneuro.org/datasets/ds004395); [lab data page](https://memory.psych.upenn.edu/Data) |
| **License** | CC0 |
| **Why it matters** | Largest EEG memory dataset in existence. Canonical dataset for temporal context modeling — directly tests TCM/KV memory predictions at scale. EEG decoders track encoding and retrieval dynamics. Serial position effects, temporal contiguity, and semantic clustering analyses built into the data structure. |

---

### 8. Bornstein & Norman — Reinstated Episodic Context Guides Sampling

| | |
|---|---|
| **Publication** | Bornstein, A.M. & Norman, K.A. (2017). Reinstated episodic context guides sampling-based decisions for reward. *Nature Neuroscience*, *20*(7), 997–1003. |
| **Lab** | Princeton Neuroscience Institute |
| **Task** | Participants chose decks in distinct visual scene contexts ("casino rooms"). Payoff structure shifted midway — a previously unrewarded deck became rewarding, dissociating reminded-trial from reminded-context effects. Memory probes (object images) triggered episodic retrieval. fMRI scene classifier (PPA) quantified context reinstatement. |
| **N** | 32 |
| **Modality** | fMRI (BOLD, 3 runs: learn, loc, test) + behavioral |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 2 / Models: 3 / N: 2 = **14** |
| **Access** | [OpenNeuro ds001607](https://openneuro.org/datasets/ds001607) |
| **License** | CC0 (OpenNeuro) |
| **Why it matters** | Demonstrates that episodic sampling for reward-guided choice operates at two levels: the reminded trial AND other trials sharing the same context. fMRI-measured scene reinstatement in PPA predicted the context reward effect trial-by-trial. Computational model dissociates trial-level vs. context-level episodic influences. Directly tests the KV memory framework's prediction that key-based retrieval retrieves entire associated contexts, not just individual items. |

---

### 9. Bakkour et al. — Hippocampus Supports Deliberation During Value-Based Decisions

| | |
|---|---|
| **Publication** | Bakkour, A., Palombo, D.J., Zylberberg, A., Kang, Y.H.R., Reid, A., Verfaellie, M., Shadlen, M.N., Shohamy, D. (2019). The hippocampus supports deliberation during value-based decisions. *eLife*, *8*, e46080. |
| **Lab** | Shohamy Lab & Shadlen Lab, Columbia University |
| **Task** | 3-task fMRI design: (1) FoodChoice — 150 unique food pairs with varying Δvalue, (2) ColorDots — perceptual decision with varying coherence, (3) Memory recognition — 100 old + 100 new objects. Also tested amnesic patients (N=6) vs. controls (N=14) on same tasks outside scanner. |
| **N** | 30 (fMRI) + 20 (patient study) |
| **Modality** | fMRI (3 tasks) + behavioral (trial-level CSVs) + NeuroVault maps + drift-diffusion modeling |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 2 / Models: 3 / N: 2 = **14** |
| **Access** | [OpenNeuro ds002006](https://openneuro.org/datasets/ds002006); [NeuroVault BOWMEEOR](https://neurovault.org/collections/BOWMEEOR); eLife source data + code |
| **License** | CC0 |
| **Why it matters** | Direct within-subject comparison of value-based vs. perceptual decision-making. Hippocampal BOLD increased with deliberation time, selectively for value-based (not perceptual) decisions. Amnesic patients showed intact perceptual decisions but more stochastic value-based choices — causal evidence for hippocampus in value deliberation. Drift-diffusion modeling quantifies memory's contribution to decision parameters. |

---


### 10. StudyForrest

| | |
|---|---|
| **Publication** | Hanke, M. et al. (2014). A high-resolution 7-Tesla fMRI dataset from complex natural stimulation with an audio movie. *Scientific Data*, *1*, 140003. |
| **Lab** | Psychoinformatics Lab, OvGU Magdeburg / Forschungszentrum Jülich |
| **Task** | Watching/listening to *Forrest Gump* (~2 hr) under naturalistic conditions. Extensions: eye-tracking, DWI, retinotopic mapping. |
| **N** | 20 (core 7T); multiple sub-datasets |
| **Modality** | 7T fMRI (1.2mm isotropic), 3T fMRI, T1/T2, DWI, eye-tracking, cardiac/respiration |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 3 / Annotations: 1 / Models: 1 / N: 2 = **12** |
| **Access** | [OpenNeuro ds000113](https://openneuro.org/datasets/ds000113); [studyforrest.org](https://www.studyforrest.org) |
| **License** | PDDL / CC0 |
| **Why it matters** | Highest spatial resolution of any narrative dataset (7T, 1.2mm isotropic). Multi-modal (fMRI + eye-tracking + DWI + physiology). FreeSurfer parcellations for all subjects. Enables fine-grained mapping of narrative processing across cortical layers. |

---

### 11. Naturalistic Neuroimaging Database (NNDb v2.0)

| | |
|---|---|
| **Publication** | Aliko, S., Huang, J., Gheorghiu, F., Meliss, S., & Skipper, J.I. (2020). A naturalistic neuroimaging database for understanding the brain using ecological stimuli. *Scientific Data*, *7*, 347. |
| **Lab** | Language, Action, and Brain Lab, UCL |
| **Task** | Watched one full-length movie (~2 hr) + NIH Toolbox behavioral battery. 10 different movies across subjects. |
| **N** | 86 (~8–9 per movie) |
| **Modality** | fMRI (BOLD) + structural T1w + NIH Toolbox cognitive/behavioral |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 2 / Annotations: 2 / Models: 1 / N: 3 = **13** |
| **Access** | [OpenNeuro ds002837](https://openneuro.org/datasets/ds002837) |
| **License** | CC BY 4.0 |
| **Why it matters** | 10 diverse movies (*12 Years a Slave*, *500 Days of Summer*, *Back to the Future*, *Citizen Kane*, *Little Miss Sunshine*, *Pulp Fiction*, *The Prestige*, *Shawshank Redemption*, *The Usual Suspects*, *Split*). Multi-movie design enables cross-narrative generalization — critical for testing whether event structure representations are narrative-invariant. |

---

### 12. Grand Budapest Hotel fMRI

| | |
|---|---|
| **Publication** | Visconti di Oleggio Castello, M., Chauhan, V., Jiahui, G., & Gobbini, M.I. (2020). An fMRI dataset in response to "The Grand Budapest Hotel", a socially-rich, naturalistic movie. *Scientific Data*, *7*, 383. |
| **Lab** | Dartmouth College (Gobbini Lab) |
| **Task** | Watched ~25 min of *The Grand Budapest Hotel* |
| **N** | 25 |
| **Modality** | fMRI (BOLD) + T1w structural |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 2 / Annotations: 2 / Models: 1 / N: 2 = **12** |
| **Access** | [OpenNeuro ds003017](https://openneuro.org/datasets/ds003017) |
| **License** | CC0 |
| **Why it matters** | Rich social-cognitive content with large cast and famous faces. Annotated with face-identity information. Suitable for studying how narrative understanding integrates social cognition with event structure — persona-based narrative representation. |

---

### 13. Paranoia Dataset

| | |
|---|---|
| **Publication** | Finn, E.S., Corlett, P.R., Chen, G., Bandettini, P.A., & Constable, R.T. (2018). Trait paranoia shapes inter-subject synchrony in brain activity during an ambiguous social narrative. *Nature Communications*, *9*, 2043. |
| **Lab** | Yale fMRI Center (Finn Lab, now Dartmouth) |
| **Task** | Listened to ~22-min original audio narrative describing an ambiguous social scenario, designed to elicit individual differences in paranoid interpretation |
| **N** | 22 |
| **Modality** | fMRI (TR=1.0s) + structural + behavioral paranoia scores |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 2 / Annotations: 2 / Models: 1 / N: 2 = **12** |
| **Access** | [OpenNeuro ds001338](https://openneuro.org/datasets/ds001338) |
| **License** | CC0 |
| **Why it matters** | Unique design: same narrative interpreted differently by different subjects. Audio + transcript included. Directly relevant to studying how prior beliefs and individual differences shape narrative event encoding — a key question for schema-guided memory models. |

---

### 14. Ngo et al. (2020) — Pattern Separation vs. Pattern Completion

| | |
|---|---|
| **Publication** | Ngo, C.T. et al. (2020). Pattern separation and pattern completion: Behaviorally separable processes? *Memory & Cognition*. |
| **Lab** | Newcombe Lab, Temple University |
| **Task** | Pattern separation (mnemonic discrimination with lures) + pattern completion (holistic recollection) — two distinct tasks in same participants |
| **N** | Not stated (in OSF data) |
| **Modality** | Behavioral |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 1 / N: 1 = **9** (behavioral-only; excellent for its domain) |
| **Access** | [OSF raw data](https://osf.io/he3wn/); [second-level](https://osf.io/5k8jx/); [stimuli](https://osf.io/pjy28/); [pre-reg](https://osf.io/b8c2h) |
| **License** | CC BY 4.0 |
| **Why it matters** | Rare direct comparison of separation vs. completion within-subject. Pre-registered. Raw trial-by-trial data. Critical for testing whether the same representational mechanisms support both processes. |

---

### 15. mpt4mst — MPT Models of MST (Lee & Stark, 2022)

| | |
|---|---|
| **Publication** | Lee, M.D. & Stark, C.E.L. (2022). Bayesian modeling of the MST using Multinomial Processing Trees. *Behaviormetrika*. |
| **Lab** | UC Irvine (Lee & Stark) |
| **Task** | Standard MST: Old-New (2-choice) and Old-Similar-New (3-choice) versions |
| **N** | 21 (13F, mean age 21) |
| **Modality** | Behavioral (web-based jsPsych/JATOS) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 3 / N: 2 = **12** |
| **Access** | [GitHub: mpt4mst](https://github.com/mdlee/mpt4mst) |
| **License** | Not stated |
| **Why it matters** | Best MST dataset for computational modeling. Trial-by-trial data + working MPT Bayesian models. ρ (remembering) and τ (lure discrimination) parameters estimated per subject. Directly relevant to modeling pattern separation in the DG pathway of KV memory. |

---

### 16. EMBAM — Episodic Memory Behavioral Analysis in MATLAB

| | |
|---|---|
| **Publication** | Multiple papers from Computational Memory Lab (Kahana, Penn) and Vanderbilt CML (Polyn) |
| **Lab** | Kahana Lab (Penn) & Polyn Lab (Vanderbilt) |
| **Task** | Free-recall experiments with organizational analysis (temporal clustering, semantic clustering) |
| **N** | Varies by experiment (data/ directory) |
| **Modality** | Behavioral |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 3 / N: 2 = **12** |
| **Access** | [GitHub: EMBAM](https://github.com/vucml/EMBAM) |
| **License** | LGPL-3.0 |
| **Why it matters** | Gold-standard free-recall data from established labs. Well-documented organizational scoring. Temporal clustering analysis directly relevant to KV memory's recency and contiguity predictions. |

---

### 17. ds004920 — Social and Nonsocial Reward Processing

| | |
|---|---|
| **Publication** | Smith, D., Wyngaarden, J., Sharp, C. et al. (2024). An fMRI dataset of social and nonsocial reward processing in young adults. *Data in Brief*. |
| **Lab** | Temple University (Jarcho/Fareri Labs) |
| **Task** | 4 fMRI tasks: Social Incentive Delay, Card Guessing Task (monetary reward), social/nonsocial viewing, resting state |
| **N** | 59 |
| **Modality** | fMRI (BOLD) + structural T1w + extensive questionnaires |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 2 / Annotations: 1 / Models: 1 / N: 3 = **12** |
| **Access** | [OpenNeuro ds004920](https://openneuro.org/datasets/ds004920) |
| **License** | CC0 |
| **Why it matters** | Only open fMRI dataset with both social and monetary reward paradigms in the same subjects. Extensive questionnaire battery (reward sensitivity, substance use, psychosocial measures). Can serve as a foundation for studying reward-memory interactions if combined with memory task data. |

---

### 18. Hebb Repetition Effect (OSF p2xfe)

| | |
|---|---|
| **Publication** | "Revisiting Hebb: New Insights Into the Mechanisms of Repetition Learning" (2026, *Perspectives on Psychological Science*) |
| **Lab** | Not specified |
| **Task** | Hebb Repetition Effect: immediate serial recall with repeating sequences interspersed among non-repeating lists |
| **N** | Not stated (in OSF data) |
| **Modality** | Behavioral |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 2 / N: 1 = **10** (estimated) |
| **Access** | [OSF p2xfe](https://osf.io/p2xfe/) |
| **License** | OSF standard |
| **Why it matters** | Directly tests repetition learning — the gradual strengthening of sequence representations over repeated exposures. Relevant to the lingering memory hypothesis and the KV memory framework's predictions about repetition effects. |

---

### 19. Osth & Dennis (2015) — Sources of Interference in Recognition Memory

| | |
|---|---|
| **Publication** | Osth, A.F. & Dennis, S. (2015). Sources of interference in item and associative recognition memory. *Psychological Review*. |
| **Lab** | Not specified |
| **Task** | Recognition memory with item and associative interference manipulations |
| **N** | Not stated (in OSF data) |
| **Modality** | Behavioral |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 3 / N: 1 = **11** (estimated) |
| **Access** | [OSF v7p2f](https://osf.io/v7p2f/) |
| **License** | OSF standard |
| **Why it matters** | Only openly available interference dataset with full computational model code (JAGS Bayesian). Directly relevant to KV memory's predictions about proactive/retroactive interference and the role of key-value binding in interference resolution. |

---

### 20. Rutishauser Movie-Watching + Recognition Memory

| | |
|---|---|
| **Publication** | Keles, U. et al. (2024). A multimodal dataset of human single-neuron, intracranial EEG, and fMRI activity during movie watching and recognition memory. *Scientific Data*, *11*, 214. |
| **Lab** | Rutishauser Lab, Cedars-Sinai |
| **Task** | (1) Watch 8-min Hitchcock film excerpt ("Bang! You're Dead"); (2) Recognition memory test for movie content |
| **N** | 20 (epilepsy patients); 11 also had fMRI |
| **Modality** | Single-neuron recordings + iEEG + fMRI (3T) + eye-tracking — amygdala, hippocampus, medial frontal cortex |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 3 / Annotations: 2 / Models: 1 / N: 1 = **12** |
| **Access** | iEEG: [DANDI:000623](https://dandiarchive.org/dandiset/000623); fMRI: [OpenNeuro ds004798](https://openneuro.org/datasets/ds004798); [GitHub](https://github.com/rutishauserlab/bmovie-release-NWB-BIDS) |
| **License** | BSD 3-Clause (code); data terms vary by platform |
| **Why it matters** | Only open dataset combining single-neuron resolution in human hippocampus/amygdala with whole-brain fMRI and eye-tracking during a narrative memory task. Event-boundary-tuned neurons at scene cuts. Memory-selective (familiarity-responsive) neurons identified. Spans spatial (allocentric scene navigation) and episodic memory (recognition of narrative content). Arguably the richest multi-resolution memory dataset. |

---

### 21. Spatial Navigation Memory of Object Locations

| | |
|---|---|
| **Publication** | Computational Memory Lab data share. OpenNeuro ds005522. |
| **Lab** | Computational Memory Lab, UPenn (Michael Kahana) |
| **Task** | Virtual 2D spatial navigation + object location memory. Each trial: (1) passively driven to a visible object location from 2 different viewpoints, (2) object removed, self-navigate to remembered location. 48 experimental trials per session. |
| **N** | 58 (epilepsy patients with depth electrodes) |
| **Modality** | Intracranial EEG (iEEG) — ECoG and SEEG; electrode localization in MNI/Talairach |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 2 / Models: 1 / N: 2 = **12** |
| **Access** | [OpenNeuro ds005522](https://openneuro.org/datasets/ds005522) |
| **License** | CC0 |
| **Why it matters** | Direct recordings from hippocampus/entorhinal cortex during spatial memory encoding and retrieval. Spatial coordinates of object locations, navigation trajectories, and response coordinates enable study of place-cell-like and grid-cell-like representations during human spatial memory. Critical for testing the spatial component of KV memory's key-to-position mapping predictions. |

---

### 22. Naturalistic Free Recall Dataset

| | |
|---|---|
| **Publication** | Raccah, O. et al. (2024). The Naturalistic Free Recall Dataset: Four stories, hundreds of participants, and high-fidelity transcriptions. *Scientific Data*, *11*, 1317. |
| **Lab** | Gureckis Lab, NYU / Max Planck Institute |
| **Task** | Participants listened to 4 spoken narratives (stories), then freely recalled them verbally. All recalls transcribed. |
| **N** | 229 participants, each listened to 2 stories |
| **Modality** | Behavioral (transcribed verbal recalls) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 2 / Models: 1 / N: 3 = **12** |
| **Access** | [GitHub](https://github.com/phoebsc/Naturalistic-Free-Recall-Dataset) |
| **License** | CC BY 4.0 |
| **Why it matters** | Rich temporal structure in narrative recall. Enables analysis of event segmentation, temporal compression, and serial position effects in naturalistic (rather than list-learning) settings. Directly bridges TCM predictions with ecological narrative memory — exactly the domain of the KV memory framework. |

---

### 23. Natural Scenes Dataset (NSD)

| | |
|---|---|
| **Publication** | Allen, E.J. et al. (2022). A massive 7T fMRI dataset to bridge cognitive neuroscience and artificial intelligence. *Nature Neuroscience*, *25*, 116–126. |
| **Lab** | Kendrick Kay (UMN) / Tolias (Baylor) / multi-lab consortium |
| **Task** | Continuous recognition memory: viewed 10,000 natural scene images (MS-COCO) repeated 3× across 30–40 scanning sessions. Per-trial recognition judgment (old/new) + remember/know report. |
| **N** | 8 (ultra-dense sampling: ~30,000 trials per participant) |
| **Modality** | 7T fMRI (1.8mm isotropic, whole-brain) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 2 / Annotations: 3 / Models: 1 / N: 0 = **12** |
| **Access** | [naturalscenesdataset.org](https://naturalscenesdataset.org) — Data Access Agreement required |
| **License** | Terms of use via data agreement |
| **Why it matters** | Most extensive rich-stimulus associative/recognition memory dataset. COCO object/scene annotations, remember/know responses per trial, 7T high-resolution fMRI. Voxel-wise tuning maps predict brain responses to novel images. Enables study of how visual/scene representations are transformed into memory representations at the individual-voxel level. |

---

### 24. Cam-CAN — Cambridge Centre for Ageing and Neuroscience

| | |
|---|---|
| **Publication** | Shafto, M.A. et al. (2014). The Cambridge Centre for Ageing and Neuroscience (Cam-CAN) study protocol. *BMC Neurology*, *14*, 204. Multiple subsequent publications. |
| **Lab** | University of Cambridge / MRC Cognition and Brain Sciences Unit |
| **Task** | **Movie watching fMRI**: ~517 participants watched "Bang! You're Dead" (same Hitchcock excerpt as Rutishauser ds004798) + post-scan recognition memory for movie content. Also: Famous Faces Test, Face-Name Association, CANTAB Paired Associates Learning, Temporal Order Memory. |
| **N** | 650+ (ages 18–88, cross-sectional lifespan) |
| **Modality** | 3T multimodal MRI (structural, resting fMRI, task fMRI, MEG), cognitive battery |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 3 / Annotations: 1 / Models: 0 / N: 3 = **12** |
| **Access** | [cam-can.mrc-cbu.cam.ac.uk](https://cam-can.mrc-cbu.cam.ac.uk/dataset/) — Data Sharing Agreement required |
| **License** | DSA required |
| **Why it matters** | Most comprehensive lifespan episodic memory dataset. Movie-watching fMRI with the same stimulus as Rutishauser (enabling cross-dataset comparison). Enables study of how episodic memory representations change with age across multiple memory tasks in the same subjects — from young adulthood through old age. |

---

### 25. Luettgau et al. — Decisions Bias Future Choices by Modifying Hippocampal Memories

| | |
|---|---|
| **Publication** | Luettgau, L. et al. (2020). Decisions bias future choices by modifying hippocampal associative memories. *Nature Communications*, *11*, 3318. |
| **Lab** | University of Hamburg/UKE (collaborating with Shohamy Lab) |
| **Task** | Participants first learned stimulus-reward associations (conditioning), then made repeated choices between stimuli *without outcome feedback*. The core manipulation: merely making a choice between previously learned stimuli modified subsequent preferences and hippocampal representations. |
| **N** | Not stated in summary (check paper) |
| **Modality** | fMRI + behavioral choice data |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 1 / Models: 2 / N: 1 = **11** |
| **Access** | [GitHub: revaluation](https://github.com/LLuettgau/revaluation); [OpenCogData](https://nimh-dsst.github.io/OpenCogData/luettgau-et-al-2020/) |
| **License** | MIT |
| **Why it matters** | Captures a closed loop: memory retrieval → decision → memory modification. Choice-induced hippocampal representational changes correlated with future decision biases — demonstrating that decisions themselves reshape associative memories without external feedback. Critical for understanding how episodic memory representations evolve dynamically through decision-making. |

---

### 26. Bornstein, Aly et al. — Associative Memory Modulates Perceptual Decisions

| | |
|---|---|
| **Publication** | Bornstein, A.M., Aly, M., Feng, S.F., Turk-Browne, N.B., Norman, K.A., Cohen, J.D. (2023). Associative memory retrieval modulates upcoming perceptual decisions. *Cognitive, Affective, & Behavioral Neuroscience*, *23*, 645–665. |
| **Lab** | Princeton / Columbia / Yale |
| **Task** | Participants learned scene-face associations. During a subsequent perceptual decision task (face/house discrimination with noise), preceding scene cues triggered memory retrieval that biased perceptual evidence accumulation. |
| **N** | Not stated in summary (check paper) |
| **Modality** | fMRI (BOLD) + behavioral |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 2 / Annotations: 2 / Models: 3 / N: 1 = **13** |
| **Access** | [OpenNeuro ds001614](https://openneuro.org/datasets/ds001614); [GitHub: combray_public](https://github.com/uciccnl/combray_public) |
| **License** | CC0 |
| **Why it matters** | Memory retrieval → perceptual decision coupling. Drift-diffusion model shows retrieved memories shift the starting point of evidence accumulation. fMRI tracks neural reinstatement during decision-making. Uniquely combines associative memory with perceptual psychophysics in a single paradigm. |

---

### 27. Biderman & Shohamy — Memory Shapes Value of Unchosen Options

| | |
|---|---|
| **Publication** | Biderman, N. & Shohamy, D. (2021). Memory and decision making interact to shape the value of unchosen options. *Nature Communications*, *12*, 4648. |
| **Lab** | Shohamy Lab, Columbia University |
| **Task** | Multi-phase "art dealer" task (5 experiments): Phase 1 — deliberated between 12 pairs, choosing one. Phase 2 — only chosen paintings received auction outcomes (gain/no-gain). Phase 3 — new choices between both chosen AND unchosen pairs. Surprise associative memory test. |
| **N** | 612 across 5 experiments (pilot=93; Exp1=235 preregistered; Exp2=96; Exp3=95; Exp4=93) |
| **Modality** | Behavioral (choice + memory + ratings) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 2 / Models: 2 / N: 3 = **13** |
| **Access** | [Data: Zenodo](https://doi.org/10.5281/zenodo.4926569); [Code: Zenodo](https://doi.org/10.5281/zenodo.4926568); [OSF prereg](https://osf.io/chsvw) |
| **License** | Open (GitHub/Zenodo) |
| **Why it matters** | Demonstrates "inverse decision bias": unchosen items paired with unrewarded chosen items were preferred over those paired with rewarded chosen items. This bias correlated with associative memory strength for the original deliberation pairs. Value is assigned to items *not directly experienced* through associative memory — exactly the mechanism KV memory predicts for key-based value propagation. |

---

### 28. Nicholas & Mattar — Episodic Memory Facilitates Flexible Decision-Making

| | |
|---|---|
| **Publication** | Nicholas, J. & Mattar, M.G. (2026). Episodic memory facilitates flexible decision-making via access to detailed events. *Nature Human Behaviour*, *10*, 760–776. |
| **Lab** | Mattar Lab, New York University |
| **Task** | Novel multi-feature decision task (5 experiments). Participants encoded individual events containing multiple features without knowing which would later be relevant for decisions. In a subsequent phase, they made choices based on specific event features to maximize earnings — testing whether episodic memory's rich representational capacity enables flexible decisions under uncertainty. |
| **N** | 535 across 5 experiments |
| **Modality** | Behavioral (choice data) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 2 / Models: 2 / N: 3 = **13** |
| **Access** | [GitHub: nm2025_emdm](https://github.com/jonathanicholas/nm2025_emdm) |
| **License** | Open (GitHub) |
| **Why it matters** | Directly tests the adaptive function of episodic detail: people access detailed episodic memories for decisions only when it is *uncertain at encoding* which features will matter later. When feature relevance is known in advance, reliance on episodic retrieval decreases. Demonstrates demand-sensitive, adaptive memory use — critical for understanding when and why episodic memory is recruited for decision-making. |

---

### 29. Harhen & Bornstein — Overharvesting in Patch Foraging

| | |
|---|---|
| **Publication** | Harhen, N.C. & Bornstein, A.M. (2023). Overharvesting in human patch foraging reflects rational structure learning and adaptive planning. *PNAS*, *120*(29), e2218155120. |
| **Lab** | Bornstein Lab, UC Irvine |
| **Task** | Patch foraging task: participants decided when to leave depleting patches. The task required learning the underlying patch structure to optimize foraging. |
| **N** | Not stated in summary (check paper) |
| **Modality** | Behavioral (foraging choices) |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 0 / Annotations: 1 / Models: 3 / N: 1 = **10** |
| **Access** | [GitHub](https://github.com/noraharhen/Harhen-Bornstein-2023-Overharvesting-as-Rational-Learning) |
| **License** | Open (GitHub) |
| **Why it matters** | Memory-guided foraging paradigm where decisions about when to leave a patch depend on learned structure. Apparent "overharvesting" reflects rational structure learning. Directly tests the interaction between episodic structure inference and value-based foraging — a natural extension of the KV memory framework to foraging decisions. |

---



### 30. Courtois NeuroMod (CNeuroMod)

| | |
|---|---|
| **Publication** | Bellec, P., Boyle, J. et al. Multiple papers. |
| **Lab** | CRIUGM, Université de Montréal |
| **Task** | Dense-sampling: 100+ hr functional neuroimaging per subject including movies, video games, cognitive tasks |
| **N** | 6 (deeply phenotyped) |
| **Modality** | 3T fMRI (multiband), structural, cardiac/respiratory, skin conductance, eye-tracking, MEG |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 3 / Annotations: 1 / Models: 0 / N: 0 = **9** |
| **Access** | [cneuromod.ca](https://www.cneuromod.ca/) |
| **License** | Registered access + institutional DTA |
| **Why it matters** | Ultra-dense within-subject sampling enables precision functional mapping. 100+ hr fMRI per subject. Multi-modal (fMRI + MEG + eye-tracking + physiology). However, access requires DTA and the small N limits group-level analyses. |

---

### 31. MOUS — Mother of Unification Studies

| | |
|---|---|
| **Publication** | Schoffelen, J.-M., Oostenveld, R., Lam, N.H.L. et al. (2019). A 204-subject multimodal neuroimaging dataset to study language processing. *Scientific Data*, *6*, 37. |
| **Lab** | Donders Institute / MPI for Psycholinguistics, Nijmegen |
| **Task** | Language comprehension: read or listened to Dutch sentences (normal vs. scrambled; complex vs. simple). Blocked design. |
| **N** | 204 (100M/104F), split across auditory (102) and visual (102) groups |
| **Modality** | MEG (275-channel CTF, 1200 Hz) + task fMRI (3T) + resting-state fMRI + T1w + DWI (68 directions) |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 3 / Annotations: 1 / Models: 0 / N: 3 = **12** (downgraded due to blocked design less suited for temporal dynamics) |
| **Access** | [Donders Repository](http://hdl.handle.net/11633/di.dccn.DSC_3011020.09_236) |
| **License** | CC BY 4.0 (registration + click-through DUA) |
| **Why it matters** | Largest combined MEG + fMRI dataset (204 subjects). Millisecond + millimeter resolution. However, blocked sentence-level design is less suited for continuous narrative event segmentation than naturalistic story datasets. |

---

### 32. Raiders of the Lost Ark

| | |
|---|---|
| **Publication** | Haxby, J.V. et al. (2011). A common, high-dimensional model of the representational space in human ventral temporal cortex. *Neuron*, *72*, 404–416. |
| **Lab** | Haxby Lab, Dartmouth |
| **Task** | Watched full-length *Raiders of the Lost Ark* (~2 hr) in 8 runs across 2 sessions |
| **N** | 11 |
| **Modality** | fMRI (3T) + T1w |
| **Richness score** | Trial: 2 / Individual: 2 / Neural: 2 / Annotations: 1 / Models: 2 / N: 1 = **10** |
| **Access** | [GitHub: raiders_data](https://github.com/HaxbyLab/raiders_data); [Neuroscout](https://neuroscout.org/dataset/10) |
| **License** | Open access (stimulus copyrighted) |
| **Why it matters** | Hyperalignment-ready. Full 2-hr movie. Associated with extensive analysis framework via Neuroscout. |

---

### 33. Human Connectome Project

| | |
|---|---|
| **Publication** | Van Essen, D.C. et al. (2013). The WU-Minn Human Connectome Project: An overview. *NeuroImage*, *80*, 62–79. |
| **Lab** | WU-Minn HCP Consortium |
| **Task** | 7 task-fMRI runs: (1) Working Memory N-back (faces, places, tools, body parts; 0-back vs 2-back), (2) Relational Processing (second-order relational reasoning with object pairs), (3) Gambling (monetary reward/loss), (4) Motor, (5) Language, (6) Social Cognition, (7) Emotion Processing. Extensive behavioral battery including Penn Word Memory Test. |
| **N** | ~1,200 (S1200 release) |
| **Modality** | 3T fMRI (multiband) + structural + DWI + resting-state + MEG (subset) + extensive cognitive/behavioral battery + genetic data |
| **Richness score** | Trial: 2 / Individual: 3 / Neural: 3 / Annotations: 1 / Models: 0 / N: 3 = **12** |
| **Access** | [humanconnectome.org](https://www.humanconnectome.org/) |
| **License** | Registration + Open Access Data Use Terms |
| **Why it matters** | Gold-standard large-N fMRI dataset. Working Memory N-back and Relational Processing tasks engage episodic/associative memory systems, though neither involves explicit encoding/retrieval instructions. The behavioral battery includes the Penn Word Memory Test, enabling individual-differences analyses linking brain function to memory performance. Dense sampling per subject (14 task-fMRI runs). |

---

### 34. PSPC — Pattern Separation & Completion in Early Childhood

| | |
|---|---|
| **Publication** | Not yet published. |
| **Lab** | Newcombe Lab, Temple University |
| **Task** | Mnemonic discrimination (pattern separation) + holistic recollection (pattern completion) in children |
| **N** | Not stated |
| **Modality** | Behavioral (PsychoPy) |
| **Richness score** | Trial: 3 / Individual: 3 / Neural: 0 / Annotations: 1 / Models: 1 / N: 0 = **8** |
| **Access** | [GitHub: PSPC](https://github.com/samsydco/PSPC) |
| **License** | MIT |
| **Why it matters** | Raw PsychoPy output data with dependency analysis code. MIT license. Useful for developmental comparison of pattern separation/completion processes. |

---

### 35. UK Biobank

| | |
|---|---|
| **Publication** | Sudlow, C. et al. (2015). UK Biobank: An open access resource for identifying the causes of a wide range of complex diseases. *PLoS Medicine*, *12*, e1001779. |
| **Lab** | UK Biobank (multi-institution) |
| **Task** | **Pairs Matching (visual episodic memory):** Remember locations of 6 card-pairs, errors counted (Field ID: 399). **Prospective Memory:** Remember to perform action at specified time (Field ID: 20018). **Numeric Memory** (digit span). Brief computerized cognitive screens embedded in a comprehensive health/imaging protocol. |
| **N** | ~500,000 total; ~100,000 with brain imaging (by 2023) |
| **Modality** | 3T multimodal brain imaging (T1, T2, DWI, resting + task fMRI), cognitive tests, genetics, health records |
| **Richness score** | Trial: 1 / Individual: 3 / Neural: 2 / Annotations: 0 / Models: 0 / N: 3 = **9** |
| **Access** | [ukbiobank.ac.uk](https://www.ukbiobank.ac.uk) — application with institutional approval + fee |
| **License** | Restricted; research-only |
| **Why it matters** | Uniquely enables linking episodic memory to brain imaging, genetics, and health outcomes at population scale. However, memory tasks are very brief screens (6 card-pair locations, one prospective memory action) — not deep experimental paradigms. Best used for individual-differences and brain-health-memory association studies, not for computational modeling of memory mechanisms. |

---

### 36. ABCD Study — Adolescent Brain Cognitive Development

| | |
|---|---|
| **Publication** | Casey, B.J. et al. (2018). The Adolescent Brain Cognitive Development (ABCD) Study. *Developmental Cognitive Neuroscience*, *32*, 43–54. |
| **Lab** | Multi-site consortium (21 sites across US) |
| **Task** | **Picture Sequence Memory Test** (NIH Toolbox): remember and reproduce sequence of pictured activities — direct episodic memory measure. **List Sorting Working Memory Test**. Administered at baseline and biennial follow-ups. |
| **N** | ~11,800 children (baseline age 9–10), longitudinal with biennial imaging |
| **Modality** | 3T task fMRI + resting-state + structural + diffusion; cognitive/behavioral/environmental battery; genetic data |
| **Richness score** | Trial: 1 / Individual: 3 / Neural: 2 / Annotations: 0 / Models: 0 / N: 3 = **9** |
| **Access** | [abcdstudy.org](https://abcdstudy.org) → NDA ([nda.nih.gov/abcd](https://nda.nih.gov/abcd)) — NDA Data Use Certification required |
| **License** | NDA Data Use Certification |
| **Why it matters** | Largest longitudinal study of episodic memory development. Picture Sequence Memory Test provides a direct episodic measure across childhood and adolescence, linked to brain development trajectories. Enables study of how memory representations develop and how individual differences in memory relate to brain maturation. |

---

### 37. Noh et al. — Memory Precision and Age Predict Decision Strategies

| | |
|---|---|
| **Publication** | Noh, S.M., Singla, U.K., Bennett, I.J., Bornstein, A.M. (2023). Memory precision and age differentially predict the use of decision-making strategies across the lifespan. *Scientific Reports*, *13*, 12399. |
| **Lab** | Bornstein Lab, UC Irvine |
| **Task** | Multi-armed bandit task where outcomes were probabilistically linked to contextual cues. Individual differences in memory precision (measured via separate mnemonic similarity task) predicted reliance on episodic vs. incremental decision strategies across the lifespan. |
| **N** | Not stated in summary (check paper) |
| **Modality** | Behavioral (bandit task + mnemonic similarity task) |
| **Richness score** | Trial: 3 / Individual: 2 / Neural: 0 / Annotations: 1 / Models: 2 / N: 1 = **9** |
| **Access** | [GitHub: agebandits](https://github.com/uciccnl/agebandits) |
| **License** | Open (GitHub) |
| **Why it matters** | Links individual differences in mnemonic discrimination (pattern separation) to decision strategy selection. Older adults rely more on incremental strategies when memory precision declines. Computational modeling dissociates episodic vs. incremental contributions to choice — directly relevant to understanding how degradation of KV memory representations shifts decision strategies. |

---

