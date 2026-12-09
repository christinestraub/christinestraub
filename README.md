<p align="center">
  <img src="profile-banner.png" width="100%" alt="Christine Straub | Models that learn. Agents that ship. Systems that hold up in the real world." />
</p>

<h1 align="center">Christine Straub</h1>

<p align="center">
  <strong>Lead Machine Learning Engineer | Document AI, OCR &amp; Vision-Language Models | RL Environments &amp; Agent Evaluation</strong>
</p>

<p align="center">
  📍 San Clemente, California · 🤖 Technical Lead, Machine Learning Engineer · 🚀 9+ Years
</p>

<p align="center">
  I build production machine learning for hard inputs and the evaluations that prove it works.
</p>

<p align="center">
  <a href="https://christinemstraub.com">
    <img src="https://img.shields.io/badge/Portfolio-christinemstraub.com-0D9488?style=for-the-badge&logo=safari&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/straubchristine/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://christinemstraub.com/christine-straub-resume.pdf">
    <img src="https://img.shields.io/badge/Resume-PDF-475569?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume" />
  </a>
  <a href="mailto:christinemstraub@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## 🔬 Engineering Focus

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="focus-post-training.png" width="100%" alt="RL environments and evaluation: reward curve converging across training episodes" />
    </td>
    <td width="33%" align="center" valign="top">
      <img src="focus-computer-vision.png" width="100%" alt="Computer vision: detection frame with confidence-scored layout regions from the hi_res pipeline" />
    </td>
    <td width="33%" align="center" valign="top">
      <img src="focus-agent-systems.png" width="100%" alt="Multi-agentic systems: planner, search, tools, verify, and ship nodes with a retry loop" />
    </td>
  </tr>
</table>

## 👋 About Me

> I build **production ML systems** for hard inputs (degraded scans, untrusted agent code, adversarial documents) and ship the **evaluation and infrastructure layers** that make them hold up in the real world.

I'm a Lead Machine Learning Engineer with 9+ years shipping production AI systems across document intelligence, defense, healthcare and enterprise software. My deepest specialty is Document AI: OCR, layout-aware parsing, vision-language models (VLMs), and LLM extraction pipelines that hold up in production. I also lead teams building RL environments and agent evaluations used by frontier AI labs.

- **Document AI & OCR:** layout detection (YOLOX, YOLO-NAS, Detectron2), Tesseract and PaddleOCR tuning, reading order, table extraction, zero-shot extraction with VLMs, structured data extraction
- **LLM Systems & Evaluation:** Gemini (Vertex AI) extraction pipelines, vLLM serving (continuous batching, KV-cache tuning), structured outputs, RAG, RAGAS evaluation gates in CI/CD, MCP agents
- **RL Environments & Agent Evaluation:** RL environment design, reward functions, verifiers, synthetic data generation, anti-cheating checks, benchmark development
- **Speech Analytics & NLP:** speech-to-text pipelines, BERT-based classification, call analytics, voice-data extraction
- **Platform:** Python, FastAPI, Celery/Kafka, Docker, Kubernetes (GKE), GCP (Vertex AI, BigQuery), AWS

<p align="center">
  <img src="https://img.shields.io/badge/Experience-9%2B_Years-0EA5E9?style=for-the-badge" alt="9+ years of experience" />
  <img src="https://img.shields.io/badge/OSS-15K%2B_Star_Repo_Maintainer-10B981?style=for-the-badge" alt="Maintainer of a 15K+ star open-source repository" />
  <img src="https://img.shields.io/badge/OCR_Accuracy-%2B15%25-F59E0B?style=for-the-badge" alt="OCR accuracy raised 15%" />
  <img src="https://img.shields.io/badge/Manual_Review-40%25_Less-8B5CF6?style=for-the-badge" alt="Manual review cut by 40%" />
</p>

## 🌍 Open Source

> ### 📄 Unstructured Ecosystem
>
> One of the maintainers of [unstructured](https://github.com/Unstructured-IO/unstructured) (15K+ GitHub stars), the open-source standard for turning complex enterprise documents into LLM-ready data. Rebuilt the `hi_res` PDF parsing path (layout detection, embedded-text merge, OCR only where text is missing, reading order) and cut its peak memory on large PDFs from more than 12.9 GB to a flat 848 MB. Resolved 300+ bugs and reviewed 1,000+ PRs across the ecosystem.

<p align="center">
  <a href="https://github.com/search?q=org%3AUnstructured-IO+author%3Achristinestraub&type=pullrequests">
    <img src="https://img.shields.io/badge/View_Contributions-Unstructured--IO-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Contributions in Unstructured-IO" />
  </a>
</p>

## 💼 Experience

### 🎯 Lead Machine Learning Engineer, RL Environments & Agent Evaluation · [Bespoke Labs](https://www.bespokelabs.ai/)

Pod lead for Machine Learning and AI Engineering RL environments used by frontier AI labs to train and evaluate coding agents; led and managed 15-20 engineers. Built RL environments, reward functions, verifiers, training pipelines and automated evaluations; fine-tuned open-source models with reinforcement learning.

### 📄 Senior Machine Learning Engineer, Document AI · [Unstructured](https://unstructured.io/)

Owned the hi_res PDF/image parsing path: layout detection, OCR, reading order, and table and image extraction. Raised OCR accuracy 15%, fine-tuned layout models on 11,000+ technical PDFs (+10% layout accuracy), and evaluated 10+ VLM providers for zero-shot table structure recognition.

### 🏛️ Lead Machine Learning Engineer, Document AI · [Medici Land Governance](https://mediciland.com/)

Led 4 engineers building document intelligence for legal land records (deeds, liens, mortgages, court dockets): a production Gemini (Vertex AI) extraction pipeline, self-hosted Qwen3-VL 32B on vLLM (A100/H100), and an evaluation service gating every model release. Column detection cut manual review 40% on millions of historical court dockets.

### 🤖 Senior Machine Learning Engineer · [RIOS Intelligent Machines](https://rios.ai/)

Built the data engine behind industrial computer vision: a FiftyOne-Encord labeling plugin that cut the flagged-event-to-annotation handoff from hours to minutes for 5,000+ video sequences, 10 dataset formats for 3D computer vision and OCR research, and a synthetic OCR data generator.

### 🏥 Lead Software Engineer, AI/ML · Sapient Logic

Defense and healthcare AI: on-device OCR, language identification and English translation of French, Arabic and Chinese documents on air-gapped Android field devices (1,000+ documents), and an AWS EHR for 10,000+ users with HL7/FHIR integrations (Araya). Led a 5-engineer team taking two DoD AI prototypes to production for 10,000+ users.

### 📈 Software Engineer, Catastrophe Risk Platforms · [Moody's Analytics (RMS)](https://www.moodysanalytics.com/)

Client-facing features for RMS(one), RiskLink and RiskBrowser (Java, TypeScript, Python), enabling insurers to evaluate multi-billion-dollar portfolios with geospatial risk analysis.

## 🏆 Key Projects & Impact

- 🕸️ **Memetica (Spruce)** – **Rebuilt** the data pipeline behind a narrative and disinformation intelligence platform: ingestion, NLP preprocessing and crawl monitoring across 8+ fringe platforms in one Elasticsearch index, as primary contributor (~260 of ~375 commits); cut time to detect a broken crawler from days to the same day across 82 crawl targets (**Senior AI & Machine Learning Engineer**, freelance).
- 🤖 **RIOS Intelligent Machines** – **Built** the ML data platform behind industrial robot vision: distributed Celery/Redis pipelines, video-to-dataset ETL orchestrated with Metaflow on Kubernetes, ClearML and lakeFS dataset versioning, and a FiftyOne-to-YOLO11 training pipeline that prevents train/test leakage (**Senior Machine Learning Engineer**).

## 🔗 Find me

[christinemstraub.com](https://christinemstraub.com) · [LinkedIn](https://linkedin.com/in/straubchristine) · [christinemstraub@gmail.com](mailto:christinemstraub@gmail.com)
