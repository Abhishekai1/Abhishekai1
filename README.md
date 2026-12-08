<!-- ═══════════════════════════════ HEADER ═══════════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f1147,50:5b3fa0,100:a277ff&height=210&section=header&text=Abhishek%20Yadav&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=Trustworthy%20%C2%B7%20Multimodal%20%C2%B7%20Reliable%20AI&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Abhishek Yadav"/>

<a href="https://portf-abhishek-ai1.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=A277FF&center=true&vCenter=true&width=620&lines=M.S.+student+%40+NTOU%2C+Taiwan;Reliability+under+distribution+shift;Video+%C2%B7+Language+%C2%B7+EEG+%C2%B7+LiDAR;AI+that+knows+when+it+doesn%27t+know" alt="Typing intro"/>
</a>

<p>
  <a href="https://portf-abhishek-ai1.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-a277ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/abhishekskyyadav/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:abhishekskyyadav@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=Abhishekai1&label=Profile%20views&color=a277ff&style=for-the-badge" alt="Profile views"/>
</p>

<i>I build AI systems that hold up in the real world: models that notice distribution shift,<br/>flag their own uncertainty, and don't fail silently.</i>

</div>

<br/>

## 🧑‍🔬 About me

```python
class Abhishek:
    role       = "M.S. student & AI researcher"
    school     = "National Taiwan Ocean University (NTOU) · Taiwan 🇹🇼"
    from_      = "India 🇮🇳"
    teaching   = "TA · Web, Cloud & English Seminar courses"

    questions  = (
        "When will a model be wrong, and can it tell us first?",
        "What can we certify about a model we cannot label?",
        "How does a system stay reliable when the data shifts?",
    )
    modalities = ("video", "language", "EEG", "LiDAR + camera")
    open_to    = ("research collaborations", "PhD positions", "AI/ML engineering · LLM & RAG")
```

## 🔬 Research in progress · Dec 2026

| Project | What it asks | Status |
|:--|:--|:--:|
| **INTERACT** | Intervention-conditioned reliability for **video action anticipation under distribution shift**. Built on a V-JEPA 2 backbone and evaluated on EPIC-KITCHENS-100. | ![CVPR 2027](https://img.shields.io/badge/CVPR_2027-under_review-a277ff?style=flat-square) |
| **Weak → Strong Certification** | *What can weaker models certify about a stronger one?* **Label-free accuracy bounds** (identified sets) for a new LLM, derived from a panel of smaller labeled models. | ![ICML 2027](https://img.shields.io/badge/ICML_2027-in_preparation-61ffca?style=flat-square) |
| **Authentic-only Forgery Detection** | Can a detector trained **only on real faces** catch face swaps, reenactment and diffusion fakes it has never seen? Benchmarked on FF++, Celeb-DF, DFD, DFDC and DF40. | ![IJCAI 2027](https://img.shields.io/badge/IJCAI_2027-early_stage-ffca85?style=flat-square) |

## 📰 Latest

- **Dec 2026** · Started a new authentic-only face-forgery detection direction, aimed at IJCAI 2027
- **Nov 2026** · Submitted **INTERACT** to CVPR 2027
- **Nov 2026** · Competed in the **TMU × NTOU long-term-care hackathon** on the legacy-PDF data reorganization and re-use track
- **2026** · Shipped **[ForgeOps AI](https://forgeops-ai.up.railway.app)**, a live, multi-tenant SRE command center with RAG-grounded incident triage
- **2026** · Open-sourced **[JTransformer](https://github.com/Abhishekai1/Jtransformer_CPU)**, a transformer written from scratch in Java 21

## 📊 GitHub at a glance

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Abhishekai1&theme=aura_dark" width="100%" alt="Profile details"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Abhishekai1&theme=aura_dark" width="49%" alt="Repos per language"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Abhishekai1&theme=aura_dark" width="49%" alt="Most commit language"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Abhishekai1&theme=aura_dark" width="49%" alt="GitHub stats"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Abhishekai1&theme=aura_dark&utcOffset=8" width="49%" alt="Productive time (UTC+8)"/>

</div>

## 🏆 Selected work

### Research code

<table>
<tr>
<td width="50%" valign="top">

**[DATCAN](https://github.com/Abhishekai1/DATCAN-Deep-Learning-for-Brain-Computer-Interface)** · *calibration-free BCI*<br/>
Subject-independent SSVEP decoding that combines TRCA-style trial consistency, EEG ↔ harmonic contrastive alignment and adversarial + CORAL domain invariance.<br/>
📈 **~80%** leave-one-subject-out accuracy (12 targets) · ⚡ **100–140 bits/min** ITR at 1 s<br/>
<sub>`PyTorch` `EEG` `domain adaptation` `contrastive learning`</sub>

</td>
<td width="50%" valign="top">

**[ATLAS-RL](https://github.com/Abhishekai1/ATLAS-RL)** · *reliability-aware LLMs*<br/>
Treats reliability as a training objective, not an afterthought: paraphrased queries and corrupted retrieval, NLI-based diagnostics, and a composite score for stability, grounding and consistency.<br/>
<sub>`LLMs` `robustness` `NLI` `FAISS`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[SAFE-RAG++](https://github.com/Abhishekai1/SAFE-RAG)** · *hallucination firewall*<br/>
Causal probes (drop-top, random, shuffled context) separate **retriever-limited** from **generator-limited** failures. NLI entailment, self-consistency and token entropy then gate each answer.<br/>
<sub>`RAG` `uncertainty` `causal analysis` `RoBERTa-MNLI`</sub>

</td>
<td width="50%" valign="top">

**[TRIDENT](https://github.com/Abhishekai1/TRIDENT)** · *tri-domain AI-safety stack*<br/>
Diversity-constrained reranking against echo chambers, a DP-SGD phishing detector with conformal abstention, and local-DP exposure audits.<br/>
📉 KL to global exposure **0.233 → 0.145** · 🛡️ phishing ROC-AUC **0.982**<br/>
<sub>`differential privacy` `conformal prediction` `SHAP`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ECGT-Bio](https://github.com/Abhishekai1/ECGT-Bio)** · *counterfactual graph reasoning*<br/>
Heterogeneous graph transformer over biomedical knowledge graphs (Hetionet) with `do()`-style interventions, calibrated uncertainty, neuro-symbolic rules and IRM.<br/>
<sub>`GNNs` `causal inference` `drug repurposing`</sub>

</td>
<td width="50%" valign="top">

**[LiDAR–Camera Fusion](https://github.com/Abhishekai1/Lidar_Camera_Fusion)** · *real-time perception*<br/>
Multimodal fusion pipeline built to hold up under sparse and noisy LiDAR, validated on the KITTI benchmark.<br/>
<sub>`C++` `ROS` `OpenCV` `KITTI`</sub>

</td>
</tr>
</table>

### Systems & engineering

<table>
<tr>
<td width="50%" valign="top">

**[ForgeOps AI](https://github.com/Abhishekai1/ForgeOps-AI)** · [**live demo ↗**](https://forgeops-ai.up.railway.app)<br/>
Multi-tenant SRE command center: Gemini-powered incident triage, two-tier RAG over SOPs (embeddings with a lexical fallback) and per-org isolation.<br/>
<sub>`React 19` `TypeScript` `Express` `Gemini`</sub>

</td>
<td width="50%" valign="top">

**[JTransformer](https://github.com/Abhishekai1/Jtransformer_CPU)** · *transformers in Java 21*<br/>
A from-scratch, CPU-first transformer on ND4J with virtual-thread parallelism and INT8 quantization. Built as a multi-module Maven project.<br/>
<sub>`Java 21` `ND4J` `quantization`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ATLAS-X PRO](https://github.com/Abhishekai1/ATLAS-X)** · *observable RAG*<br/>
Grounded-generation platform that scores every answer for grounding and hallucination risk, with live latency and quality telemetry.<br/>
<sub>`RAG` `React` `Express` `Recharts`</sub>

</td>
<td width="50%" valign="top">

**[RAASP](https://github.com/Abhishekai1/reliability-ai-service-platform)** · *reliability-aware AI service*<br/>
Full-stack service that attaches confidence scoring and "uncertain" flags to every response, with persistent audit logs and a Docker deployment.<br/>
<sub>`Node.js` `SQLite` `Docker` `Tailwind`</sub>

</td>
</tr>
</table>

<sub>More: [KC-GNN](https://github.com/Abhishekai1/KC-GNN) · [LiquidTopoNet](https://github.com/Abhishekai1/NeuroTemporalGraphs) · [PINNs](https://github.com/Abhishekai1/Physics-Informed-Neural-Networks-PINNs-) · [Brain Tumour Detection](https://github.com/Abhishekai1/Brain_Tumour_Detection)</sub>

## 📚 Publications

| Paper | Venue | Area |
|:--|:--:|:--|
| *Embedding Domain-Specific Invariances into Contrastive Learning* | Manuscript | BCI · EEG |
| *Adaptive Hybrid Framework for Hallucination Detection in LLMs* | IEEE | LLM safety |
| *Decoding Breast Cancer Detection (XAI Framework)* | IEEE | Explainable medical AI |
| *Thyroid Disease Prediction for Early Recurrence* | IEEE | Clinical ML |
| *Deepfake Detection (Spatio-Temporal Analysis)* | IEEE | Media forensics |
| *3D DenseNet for Cervical Spine Fracture Detection* | IEEE · in press | Medical imaging |

📘 **Book chapters:** AI Safety · Lung Cancer Prediction

## 🧭 Experience

**🎓 M.S. Student & Teaching Assistant**, National Taiwan Ocean University, Taiwan · *current*<br/>
Research on reliable video understanding, LLM evaluation and face-forgery detection. TA for the Web, Cloud and English Seminar courses.

**🔬 Research Assistant**, Feng Chia University, Taiwan · *May 2025 – Oct 2025*<br/>
Multimodal representation learning (LiDAR + vision), fusion under noisy and sparse sensing, and generalization under temporal, spatial and sensor-level shift. Designed evaluation frameworks for reliability and failure analysis.

**🔬 Research Assistant**, Feng Chia University, Taiwan · *Oct 2024 – Jan 2025*<br/>
Adaptive interpolation for sparse LiDAR, robust representation learning from large-scale 3D data, and fusion under degraded sensor inputs, evaluated on KITTI.

**🎓 Bachelor's degree, Computer Science & Engineering**

## ⚙️ Toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,cpp,java,matlab,ros,cmake,latex&theme=dark" alt="ML and research stack"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=ts,react,nodejs,express,vite,tailwind,sqlite,docker,aws,linux,bash,git,maven&theme=dark" alt="Systems stack"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugging%20Face-15141b?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/FAISS-15141b?style=flat-square" alt="FAISS"/>
  <img src="https://img.shields.io/badge/Gemini%20API-15141b?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini API"/>
  <img src="https://img.shields.io/badge/Kaggle-15141b?style=flat-square&logo=kaggle&logoColor=20BEFF" alt="Kaggle"/>
  <img src="https://img.shields.io/badge/Slurm%20%C2%B7%20HPC-15141b?style=flat-square" alt="Slurm HPC"/>
</p>

## 🤝 Let's work together

I'm always happy to talk about **trustworthy and robust ML**, **multimodal and video understanding**, **LLM evaluation and safety**, or **biomedical AI**. I'm also open to **PhD positions** and **AI/ML engineering roles** (LLM · RAG · NLP).

📧 [abhishekskyyadav@gmail.com](mailto:abhishekskyyadav@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/abhishekskyyadav/) · 🌐 [Portfolio](https://portf-abhishek-ai1.vercel.app/)

<br/>

<div align="center">

> *Research is not just about solving problems. It's about solving the **right** problems under real-world constraints.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a277ff,50:5b3fa0,100:1f1147&height=120&section=footer" width="100%" alt=""/>

</div>
