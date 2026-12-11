# Papers

Selected publications and preprints from the AIXpert project. Each entry links to arXiv where available.

---

### MARS: Multiscale Appearance-Residual Streams for Video Forgery Detection

**Paper** (Preprint) · <a href="https://arxiv.org/abs/2611.12508" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/mars" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/mars/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Ahmed Y. Radwan, Shaina Raza.

MARS is a two-path video detector for facial manipulation and fully generated video. A residual path models multiscale spatial and temporal differences next to appearance, a semantic path scores frames, and a clip-level gate combines them. Under a shared protocol on seven datasets it reaches 91.43% average AUROC, transfers to generated video when trained only on facial manipulation, and reports the frames and regions behind each decision.

---

### MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake

**Paper** (Preprint) · <a href="https://arxiv.org/pdf/2611.31301" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a>  · **Code** · <a href="https://github.com/VectorInstitute/mozaic" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/mozaic/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **Dataset** · <a href="https://huggingface.co/datasets/vector-institute/Mozaic" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face"></a>

**Authors:** Shaina Raza, Mohamed Hafez, Ahmed Radwan, Khalid Elgazzar, Kathryn Hume.

Mozaic labels every clip by face and voice, real or fake, so a score can be traced to the picture or the sound. It asks which part is fake, how the video was made, whether the person matches a reference, and why, across 137,745 clips. Zero-shot models reach at most 35.6% on which part is fake and catch fake video far more often than fake audio (43.6% vs 7.5%). The best trained detector falls to 78.3% when the face-swap generator is held out. Paper coming.

---

### FairSense-AgentiX: An Agentic Platform for Multi-Modal Fairness and AI Risk Analysis

**Paper** (JOSS) · <a href="https://joss.theoj.org/papers/10.21105/joss.11060" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/JOSS-1B4F72?style=flat-square" alt="JOSS"></a> **Code** · <a href="https://github.com/VectorInstitute/fairsense-agentix" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/fairsense-agentix/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **PyPI** · <a href="https://pypi.org/project/fairsense-agentix/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"></a>

**Authors:** Aravind Narayanan, Karanpal Sekhon, Mahshid Alinoori, Shaina Raza.

FairSense-AgentiX is an agentic platform for fairness and AI-risk analysis on text, images, and datasets. For each input, an agent plans the check, selects tools such as OCR, vision models, embeddings, and retrieval, then critiques the result and records the steps.

---

### Harness-Aware Evaluation of LLM Agents: Systems, Benchmarks, and Protocols

**Paper** (Preprint) · <a href="https://www.preprints.org/manuscript/202609.2140" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Preprint-B31B1B?style=flat-square" alt="Preprint"></a> **Code** · <a href="https://github.com/VectorInstitute/harness-aware-evaluation" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/harness-aware-evaluation/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Ahmed Y. Radwan, Athanasios V. Vasilakos, Shaina Raza.

Survey of agent evaluation that separates backbone-model effects from the harness, environment, and scoring setup.

---

### A Unified Evaluation Framework for Trustworthy Large Language Models, Agentic AI, and Multimodal Systems

**Paper** (Preprint) · <a href="https://arxiv.org/abs/2609.19524" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a>

**Authors:** Shaina Raza, Ahmed Y. Radwan, Imran Liaquat, Kathryn Hume.

Framework for evaluating trustworthy AI across LLMs, agents, and multimodal systems. It uses eight trustworthiness dimensions, shared scoring bands, safety vetoes, and evaluation-quality checks, with links to the EU AI Act, ISO standards, and the NIST AI RMF.

---

### Stress-Testing Efficient Responsible-AI Evaluation: When Compute Savings Change Benchmark Conclusions

**Paper** (NeurIPS 2026 TAE) · <a href="https://arxiv.org/abs/2608.31108" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/sustainable-rai-evaluation" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/sustainable-rai-evaluation/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Ahmed El Kady, Aravind Narayanan, Yani Ioannou, Shaina Raza.

Study of how batching, quantization, and reduced benchmark subsets change responsible-AI conclusions on BBQ and BBQ-V: accuracy can hold while bias, reasoning quality, and subgroup results shift, and lower-precision inference can use more GPU energy rather than less.

---

### FairLens: Benchmarking Fairness in Vision-Language Models for High-Stakes Decision-Making

**Paper** (Preprint) · <a href="https://arxiv.org/abs/2609.01691" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/fairlens" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/fairlens/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **Dataset** · <a href="https://huggingface.co/datasets/vector-institute/fairlens" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face"></a>

**Authors:** Vahid Reza Khazaie, Ahmed Y. Radwan, Shaina Raza.

Fairness benchmark for vision-language models on high-stakes hiring, legal, and healthcare decisions from a face photograph. Reports parity, soundness, demographic association, and free-text bias.

---

### AgentFinVQA: A Deployable Multi-Agent Pipeline for Auditable Financial Chart QA

**Paper** (NeurIPS 2026 AABA4ET) · <a href="https://arxiv.org/abs/2606.19782" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/AgentFinVQA/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/AgentFinVQA/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Aravind Narayanan, Shaina Raza.

Multi-agent pipeline for auditable, on-premise financial chart QA. Queries are split into planning, OCR, legend grounding, visual inspection, and verification, and every step is recorded in a Model Evaluation Packet (MEP). +7.68 pp over a zero-shot baseline on FinMME, with full open-weights deployment for data residency.

---

### Detecting Deception, Not Deepfakes: Why Media Forensics Needs Social Theories

**Paper** (NeurIPS 2026 TAE) · <a href="https://arxiv.org/abs/2605.09007" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Project** · <a href="https://jesseeho.github.io/deepfake-deception/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Jessee Ho, Shweta Khushu, Shaina Raza.

Position paper arguing that artifact-based deepfake detectors miss interactive deception, and that forensics also needs a communication layer covering speech acts, conversation, and influence.

---

### Deepfakes in the Foundation-Model Era: A Survey of Forensics, Generation and Distribution Across Social Media Lifecycle

**Paper** (SSRN) · <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7761419" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Preprint-B31B1B?style=flat-square" alt="Preprint"></a> **Code** · <a href="https://github.com/VectorInstitute/deepfakes-survey-2026" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/deepfakes-survey-2026/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Shaina Raza, Jessee Ho, Ahmed Y. Radwan, Mohamed Hafez.

Survey of deepfakes from text-to-video and jointly generated audio-video models through how platforms compress, repost, and spread them, and of what forensic evidence is left when a detection decision has to be made.

---

### Position: Sustainable Open-Source AI Requires Tracking the Cumulative Footprint of Derivatives

**Paper** (ICML 2026) · <a href="https://proceedings.mlr.press/v306/raza26a.html" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/ICML-1B4F72?style=flat-square" alt="ICML"></a> **Code** · <a href="https://github.com/VectorInstitute/ai-impact-accounting/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/ai-impact-accounting/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **PyPI** · <a href="https://pypi.org/project/ai-impact-accounting/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"></a> **Dashboard** · <a href="https://huggingface.co/spaces/vector-institute/dia-dashboard" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Dashboard-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Dashboard"></a>

**Authors:** Shaina Raza, Iuliia Zarubiieva, Ahmed Radwan, Nathaniel Lesperance, Deval Pandya, Sedef Akinli Kocak, Graham Taylor.

Position paper proposing **Data and Impact Accounting (DIA)**, now also an open-source toolkit, to track energy, water, and CO₂ impact of open-source AI models and their derivatives across lineages.

---

### UnBias-Plus: Detect, Explain, and Rewrite Bias

**Paper** · <a href="https://arxiv.org/abs/2606.23412" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/unbias-plus" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/unbias-plus/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **Demo** · <a href="https://unbias-plus.vectorinstitute.ai/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Demo-FF6C00?style=flat-square" alt="Demo"></a>

**Authors:** Ahmed Y. Radwan, Ahmed ElKady, Sindhuja Chaduvula, Mohamed Hafez, Amrit Krishnan, Shaina Raza.

Open-source toolkit unifying segment-level bias classification, biased span localization, neutral text rewriting, and per-decision reasoning. Available via Python, CLI, REST API, and web interfaces.

---

### Detecting and Reasoning About Bias in Multimodal Content

**Paper** (IASEAI 2026) · <a href="https://ojs.aaai.org/index.php/IASEAI/article/view/43054" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/IASEAI-1B4F72?style=flat-square" alt="IASEAI"></a>

**Authors:** Shaina Raza et al.

Work on detecting and reasoning about bias in multimodal content.

---

### DiagFlowBench: Evaluating How Language Models Handle Off-Procedure Inputs in Grounded Diagnostic Dialogue

**Paper** (EMNLP 2026 Industry) · <a href="https://aclanthology.org/2026.emnlp-industry.108/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/EMNLP-1B4F72?style=flat-square" alt="EMNLP"></a>

**Authors:** Guillermo Gil de Avalle, Laura Maruster, Shaina Raza, Christos Emmanouilidis.

Benchmark evaluating how language models handle off-procedure inputs in grounded diagnostic dialogue.

---

### HumaniBench: A Human-Centric Framework for Large Multimodal Models Evaluation

**Paper** (ACM TIST) · <a href="https://dl.acm.org/doi/10.1145/3845999" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/ACM-0085CA?style=flat-square&logo=acm&logoColor=white" alt="ACM"></a> **Project** · <a href="https://vectorinstitute.github.io/HumaniBench/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a> **Dataset** · <a href="https://huggingface.co/datasets/vector-institute/HumaniBench" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face"></a>

**Authors:** Shaina Raza, Aravind Narayanan, Vahid Reza Khazaie, Ashmal Vayani, Ahmed Y. Radwan, Mukund S. Chettiar, Amandeep Singh, Mubarak Shah, Deval Pandya.

Fairness-focused vision-language benchmark evaluating large multimodal models across human-centric demographics and HCAI principles.

---

### SONIC-O1: A Real-World Benchmark for Evaluating Multimodal Large Language Models on Audio-Video Understanding

**Paper** (EMNLP 2026 Main) · <a href="https://aclanthology.org/2026.emnlp-main.767/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/EMNLP-1B4F72?style=flat-square" alt="EMNLP"></a> **Code** · <a href="https://github.com/VectorInstitute/sonic-o1" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a> **Dataset** · <a href="https://huggingface.co/datasets/vector-institute/sonic-o1" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&amp;logo=huggingface&amp;logoColor=000" alt="Hugging Face"></a> **Leaderboard** · <a href="https://huggingface.co/spaces/vector-institute/sonic-o1-leaderboard" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Leaderboard-FFD21E?style=flat-square&amp;logo=huggingface&amp;logoColor=000" alt="Leaderboard"></a>

**Authors:** Ahmed Y. Radwan, Christos Emmanouilidis, Hina Tabassum, Deval Pandya, Shaina Raza.

SONIC-O1, a fully human-verified real-world audio-video benchmark with 4,958 annotations across 13 conversational domains. We evaluate multimodal models on video summarization, evidence-grounded QA, and temporal event localization, and release an extensible evaluation suite to support reproducible benchmarking and robustness analysis.

---

### Evaluating and Regulating Agentic AI: A Study of Benchmarks, Metrics and Regulation

**Paper** (Information Fusion, Elsevier 2026) · <a href="https://www.sciencedirect.com/science/article/pii/S1566253526003246" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/ScienceDirect-FF6C00?style=flat-square&logo=elsevier&logoColor=white" alt="ScienceDirect"></a> **Code** · <a href="https://github.com/itsazibfarooq/agenticEvaluation" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a> **Project** · <a href="https://itsazibfarooq.github.io/agenticEvaluation/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Azib Farooq, **Shaina Raza**, Nazmul Karim, Hasan Iqbal, Athanasios V. Vasilakos, Christos Emmanouilidis.

Survey of benchmarks, metrics, and governance for evaluating agentic AI in single- and multi-agent systems, toward trustworthy and auditable agents.

---

### Generative Deepfake Videos in the Foundation-Model Era: A Timeline of Eroding Trust in Visual Evidence

**Paper** (MAD '26, ACM) · <a href="https://dl.acm.org/doi/full/10.1145/3810988.3812659" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/ACM-0085CA?style=flat-square&logo=acm&logoColor=white" alt="ACM"></a>

**Authors:** Shaina Raza, Jessee Ho, Mahveen Raza, Christos Emmanouilidis.

Review of the post-artifact deepfake era using a forensic-assumption framework (physiological integrity, temporal coherence, geometric consistency, semantic consistency, provenance) and five detection paradigms (spatial-frequency, temporal, multimodal, vision-language, and agentic), plus an audit of thirteen benchmarks.



---

### TRiSM for Agentic AI: A Review of Trust, Risk, and Security Management in LLM-based Agentic Multi-Agent Systems

**Paper** (AI Open, Elsevier 2026) · <a href="https://doi.org/10.1016/j.aiopen.2026.02.006" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/AI_Open-FF6C00?style=flat-square&logo=elsevier&logoColor=white" alt="AI Open"></a>

**Authors:** Shaina Raza, Ranjan Sapkota, Manoj Karkee, Christos Emmanouilidis.

A review of trust, risk, and security management (TRiSM) in LLM-based agentic and multi-agent systems.

---



### Just as Humans Need Vaccines, So Do Models: Model Immunization to Combat Falsehoods

**Paper** (WCCI 2026, IJCNN) · <a href="https://arxiv.org/abs/2505.17870" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&amp;logo=arxiv&amp;logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/shainarazavi/ai-vaccine" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a> **Project** · <a href="https://shainarazavi.github.io/ai-vaccine/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Shaina Raza, Rizwan Qureshi, Azib Farooq, Marcelo Lotif, Aman Chadha, Deval Pandya, Christos Emmanouilidis.

Position paper on **model immunization**: SFT with small doses of (false claim, correction) pairs alongside truthful data to supervise falsehoods directly. Across four open-weight families, +12 TruthfulQA and +30 misinformation-rejection points with negligible capability loss.

---

### From Features to Actions: Explainability in Traditional and Agentic AI

**Paper** · <a href="https://arxiv.org/abs/2602.06841" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&amp;logo=arxiv&amp;logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/unified-xai-evaluation-framework" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a> **Project** · <a href="https://vectorinstitute.github.io/unified-xai-evaluation-framework/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Sindhuja Chaduvula, Jessee Ho, Kina Kim, Aravind Narayanan, Mahshid Alinoori, Muskan Garg, Dhanesh Ramachandram, Shaina Raza.

Compares attribution-based explanations (SHAP, LIME) with trace-based diagnostics across static and agentic settings. Attribution is stable for static prediction (Spearman ρ = 0.86) but fails to diagnose agentic failures; trace-grounded rubrics localize breakdowns (e.g. state-tracking inconsistency 2.7× more in failed runs, −49% success), motivating trajectory-level explainability for agentic systems.

---



### Reducing Hallucinations in LLMs via Factuality-Aware Preference Learning

**Paper** (ACL 2026 Findings) · <a href="https://aclanthology.org/2026.findings-acl.1968/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/ACL-1B4F72?style=flat-square" alt="ACL Anthology"></a> **Code** · <a href="https://github.com/VectorInstitute/Factual-Preference-Alignment" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a> **Dataset** · <a href="https://huggingface.co/datasets/vector-institute/Factuality_Alignment" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&amp;logo=huggingface&amp;logoColor=000" alt="Hugging Face"></a> **Project** · <a href="https://vectorinstitute.github.io/Factual-Preference-Alignment/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Sindhuja Chaduvula, Ahmed Y. Radwan, Azib Farooq, Yani Ioannou, **Shaina Raza**.

Preference-learning method (F-DPO) that targets factuality directly, improving factuality scores while reducing hallucination rates across multiple open-weight LLMs.

---

### Transparency in Agentic AI: A Survey of Interpretability, Explainability, and Governance

**Paper** · <a href="https://doi.org/10.31224/6451" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&amp;logo=arxiv&amp;logoColor=white" alt="arXiv"></a> **Project** · <a href="https://vectorinstitute.github.io/Agentic-Transparency/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Project_page-0F7DC2?style=flat-square" alt="Project"></a>

**Authors:** Shaina Raza, Ahmed Y. Radwan, Sindhuja Chaduvula, Mahshid Alinoori, Christos Emmanouilidis.

Survey of interpretability and explainability for LLM-based agents with planning, memory, and tool use. Organized by what is inspected, what is assured, the methods used, the lifecycle stage, and who the explanation is for.

---

### Bias in the Picture: Benchmarking VLMs with Social-Cue News Images and LLM-as-Judge Assessment

**Paper** (NeurIPS 2025 LLM-eval Workshop) · <a href="https://arxiv.org/abs/2509.19659" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&amp;logo=arxiv&amp;logoColor=white" alt="arXiv"></a> **Code** · <a href="https://github.com/VectorInstitute/bias-in-the-picture-benchmark" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>

**Authors:** Aravind Narayanan, Vahid Reza Khazaie, Shaina Raza.

Benchmarking vision-language models with social-cue news images and LLM-as-judge assessment.

---

### Responsible Agentic Reasoning and AI Agents—A Critical Survey

**Paper** · <a href="https://www.techrxiv.org/users/574774/articles/1329333-responsible-agentic-reasoning-and-ai-agents-a-critical-survey" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&amp;logo=arxiv&amp;logoColor=white" alt="arXiv"></a>

**Authors:** Shaina Raza (Vector Institute), Ranjan Sapkota, Manoj Karkee (Cornell University), Christos Emmanouilidis (University of Groningen).

Critical survey of responsible agentic reasoning and AI agents.

---

<!-- Reusable badge icons (shields.io, Simple Icons). Use in HTML: <a href="URL" target="_blank" rel="noopener"><img src="BADGE_URL" alt="..."></a>
  arXiv:  https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white
  GitHub: https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white
  Hugging Face: https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000
-->
