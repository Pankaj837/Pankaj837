## Hi, I'm Pankaj Gurjar 

**Chemical Engineering undergrad at IIT Bombay** who builds machine-learning systems from first principles:
diffusion and flow-matching transformers, language models, physics-informed neural networks, and applied ML
checked on held-out data.

- **Generative models & LLMs:** Rectified Flow DiT / MMDiT trained from scratch, a decoder-only LLM stack with GQA
  and YaRN context extension
- **Scientific ML:** PINNs for forward and inverse PDE problems, physics-constrained generative design, knowledge
  graphs for equipment diagnosis
- **Applied ML:** multimodal plagiarism and AI-text detection, anomaly detection, TTS frontends, quant research
- I care about reproducibility: resumable training, verified results, and write-ups that report what didn't work.
  Every project here has tests or checks running in CI, and most write down what their results do not show.

---

### Featured projects

**Generative models & language models**

| Project | What it is | Highlight |
|---|---|---|
| [LLM](https://github.com/Pankaj837/LLM) | Decoder-only LM stack from scratch: grouped-query attention + KV cache, RoPE with Dynamic NTK / YaRN, byte-level BPE tokenizer, trainer, conditional reward model (team project) | C++/Python tokenizer parity, component-by-component verification |
| [tinyserve](https://github.com/Pankaj837/tinyserve) | LLM inference engine from scratch in C++/CUDA for Qwen2.5-0.5B: own GPU kernels, KV cache, int8 weights | 142 tokens/s on a laptop RTX 3050 vs 75 for compiled Hugging Face transformers, with matching greedy tokens |
| [DiT](https://github.com/Pankaj837/DiT) | Diffusion Transformer trained with Rectified Flow on CIFAR-10, class-conditional with CFG | Found and fixed initialization and weight-averaging bugs, then retrained: FID 174.6 → 38.7 at 50 steps, 46.5 at 8 steps (5k samples) |
| [mmdit-rectified-flow](https://github.com/Pankaj837/mmdit-rectified-flow) | Text-to-image latent **MMDiT** (SD3-style) + Rectified Flow, frozen SD-VAE and CLIP | Shows that the model memorizes captions it has seen, and that on new ones its CLIP-score is halfway between random and real images |
| [SOS_CLIP](https://github.com/Pankaj837/SOS_CLIP) | CLIP-style image–text retrieval (ResNet18 + DistilBERT) on Flickr30k | Four variants compared; on 1,000 unseen images (3 seeds) a better training recipe lifts R@1 from 38.8% to 46.2%, while hard negatives add nothing over equal extra training |
| [gpt-from-scratch](https://github.com/Pankaj837/gpt-from-scratch) | MiniGPT written from scratch in PyTorch, plus NLP and MNIST groundwork | Held-out loss 1.52 nats per character on Tiny Shakespeare, vs 1.67 for a character-count model |

**Scientific & physics-informed ML**

| Project | What it is | Highlight |
|---|---|---|
| [SOC_PINNs](https://github.com/Pankaj837/SOC_PINNs) | PINNs from autograd basics to inverse problems | Burgers' viscosity from 200 points: 0.01 % error on clean data, about 7 % with noise of standard deviation 0.05 (mean of 8 seeds) |
| [squad1-pinn](https://github.com/Pankaj837/squad1-pinn) | Installable package for physics-constrained generative design: conditioning, DiT generation, hard-constraint projection, PINN training (team project) | Gauss-Newton projection that reports the physics residual reached for each design |
| [pump_knowledge_layer](https://github.com/Pankaj837/pump_knowledge_layer) | Centrifugal-pump failure ontology, NetworkX causal graph, physics-based `diagnose_fault()` and GraphRAG grounding for LLM reports | Traceable root-cause diagnosis across 11 fault scenarios, and a failed flow sensor flagged instead of misdiagnosed |

**Applied ML & data science**

| Project | What it is | Highlight |
|---|---|---|
| [multimodal-integrity-engine](https://github.com/Pankaj837/multimodal-integrity-engine) | Plagiarism and AI-text detection across PDF, DOCX and video, including cross-modal copying | Finds all 3 planted copies among 78 pairs with no false alarm; AI-text ROC-AUC 0.94 on 54 short texts |
| [plantguard](https://github.com/Pankaj837/plantguard) | Fault detection, diagnosis and root-cause hints for a chemical plant (Tennessee Eastman simulation benchmark) | 98.1 % of faulty samples flagged at about 1 % false alarms, vs 95.6 % for dynamic PCA with the same smoothing |
| [daa-process-monitoring](https://github.com/Pankaj837/daa-process-monitoring) | Fault detection, causal graph learning and root-cause analysis on a simulated diacetone alcohol plant | Right root unit for 99.1 % of detected steps over 50 hold-out noise seeds, vs 73.9 % from contributions alone; onset timing does most of it (98.4 % without the graph) |
| [gridcast](https://github.com/Pankaj837/gridcast) | Day-ahead load and solar forecasting on German grid data, with battery planning from the forecasts | Load forecast error 2.64 % MAPE vs 2.93 % for the official grid-operator forecast (2.49 % blended with it, 2.55 % for a simple correction of the official one; one test year) |
| [24B0328-tts-bootcamp](https://github.com/Pankaj837/24B0328-tts-bootcamp) | Hindi / Hinglish TTS: text normalization and English-to-Devanagari transliteration for IndicF5 | Validation CER 0.241 → 0.065 (the Hinglish part is optimistic), 1.89× faster synthesis |
| [24B0328-nlp-bootcamp](https://github.com/Pankaj837/24B0328-nlp-bootcamp) | Scientific claim retrieval and verification on SciFact: BM25, dense and hybrid retrieval, reranking, fine-tuned NLI | On held-out SciFact claims: nDCG@10 0.87 for retrieval, F1 0.54 for verification (0.88 / 0.57 on the claims used for tuning) |
| [24B0328-cv-bootcamp](https://github.com/Pankaj837/24B0328-cv-bootcamp) | Training on CIFAR-10N, where about 40 % of the human labels are wrong | Wrong labels found with AUROC 0.90; robust loss 56.3 % vs 50.5 % for plain cross-entropy, but level with early-stopped cross-entropy (55.3 %); one seed |
| [pca-residual-control-charts](https://github.com/Pankaj837/pca-residual-control-charts) | Process monitoring with PCA residuals (Jackson & Mudholkar, 1979): Q and T² control charts, contribution plots | Reproduces the paper's worked example, checked by a test |
| [Summer_Anomaly](https://github.com/Pankaj837/Summer_Anomaly) | Factory sensor anomaly detection on 1.6 M rows with 116 : 1 imbalance | Out-of-fold anomaly F1 0.835 (macro F1 0.917); blending three boosters is no better than XGBoost alone |
| [nifty-fall-recovery](https://github.com/Pankaj837/nifty-fall-recovery) | Does NIFTY 50 bounce back after a 2 % fall? Event study with out-of-sample and falsification tests | No evidence of a bounce, in development or out-of-sample; the samples are too small to rule out a small effect |
| [object-detection-by-yolov5](https://github.com/Pankaj837/object-detection-by-yolov5) | Pedestrian detection (YOLOv5 on MOT17) + DeepSORT tracking | On unseen videos: mAP@0.5 0.60, tracking MOTA 0.30 |
| [RL-in-trading](https://github.com/Pankaj837/RL-in-trading) | Bandits, MDPs and a tabular Q-learning trading agent, tested walk-forward on five stocks over 2012-2025 | Agent +4.6% a year, buy-and-hold +19.2% |

**Software**

| Project | What it is |
|---|---|
| [ChessBot](https://github.com/Pankaj837/ChessBot) | Pure-Python chess engine (alpha-beta + PVS, transposition table, tapered eval) that stays legal under rule variants; every change accepted only via SPRT A/B matches |
| [AlphabetLauncher](https://github.com/Pankaj837/AlphabetLauncher) | Minimal Android home screen in Kotlin + Jetpack Compose with a curved, finger-following A–Z app index |
| [ml-nlp-foundations](https://github.com/Pankaj837/ml-nlp-foundations) | My ML/NLP groundwork: TF-IDF by hand, GloVe features, fine-tuning BERT (91.2% on IMDb) and GPT-2 |

---

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5B00?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-2C5BB4?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)
