<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3864,100:2D6A5F&height=180&section=header&text=Anusha%20Umashankar&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Applied%20AI%20Engineer%20%C2%B7%20Agents%20%C2%B7%20Retrieval%20%C2%B7%20Evals&descSize=18&descAlignY=58" alt="Anusha Umashankar" />
</p>

<p align="center">
  <b>I build AI agents for messy enterprise data, and the evals that keep them honest.</b>
</p>

<p align="center">
  <a href="https://anusha-umashankar.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-1F3864?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/anusha-umashankar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:anusha.u.raju@gmail.com"><img src="https://img.shields.io/badge/Email-2D6A5F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Washington%2C%20DC-4A5568?style=flat-square&logo=googlemaps&logoColor=white" alt="Washington, DC" />
  <img src="https://img.shields.io/badge/Open%20to-Applied%20AI%20roles-3FCF8E?style=flat-square" alt="Open to Applied AI roles" />
</p>

---

### 👋 Hi, I'm Anusha

Three years of NLP and LLM work in production. These days that means **LangGraph agents that call retrieval tools when they need them**, plus the **tracing and eval loop** that tells me a change made things worse before a user does. Lately I've also gone further down the stack: **pretraining data systems and PyTorch training-loop instrumentation**.

My habits: evals before features · a trace on every run · structured outputs instead of prompt warnings · cost and latency on the dashboard from day one.

---

### 🧭 How I build an agent

```mermaid
flowchart LR
    U([User query]) --> A{Agent<br/>LangGraph}
    A -- needs context --> R[(Hybrid retrieval<br/>BM25 + dense)]
    A -- needs fresh facts --> W[Web search tool]
    R --> A
    W --> A
    A --> S[Structured output<br/>schema-validated]
    S --> G{Eval gate<br/>groundedness · tool-call accuracy}
    G -- pass --> O([Answer + citations])
    G -- fail --> A
    A -.-> T[[Trace · cost · latency]]
```

---

### 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Anusha-raju/Training-Data-Execution-System">LLM Pretraining · Data system &amp; training loop</a></h4>
      A pretraining data system (tokenized shards, mixture schedule, packing, per-batch token ledger): after a hard kill, resume and replay matched an uninterrupted run <b>event for event</b>, confirmed by 27/27 independently recomputed checks. An <a href="https://github.com/Anusha-raju/Training-loop">instrumented PyTorch training loop</a>: gradient checks to 8.2 digits in float64, gradient norm as a <b>103-step early warning</b> of instability, and fp16 flushing <b>48.1%</b> of gradients against ~0 for bf16. Plus a <a href="https://github.com/Anusha-raju/v5-mixture-plan">40B-model data-mixture plan</a> (~10T tokens) with 1B and 3B proxy ablations and refutation thresholds set in advance.
      <br/><br/>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Data%20Mixtures-1F3864?style=flat-square" /> <img src="https://img.shields.io/badge/fp16%20%2F%20bf16-4A5568?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/theschoolofai/era-v5-lab">ERA V5 Lab · Benchmark decontamination</a></h4>
      Open-source fingerprinting for <b>13 LLM benchmarks</b>: <b>7.8M SHA-256 n-gram hashes</b> over <b>126K+ eval items</b>, with no benchmark text stored. Added a manifest-to-SHA-256 consistency check, a regression test, and 6 missing benchmarks to the registry. The scanner runs at <b>~225 docs/sec</b> with a <b>0.11% false-positive rate</b>.
      <br/><br/>
      <img src="https://img.shields.io/badge/LLM%20Evaluation-6A4C93?style=flat-square" /> <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" /> <img src="https://img.shields.io/badge/SHA--256-1C3C3C?style=flat-square" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://bridge.arc.gwu.edu/">BRIDGE</a></h4>
      Multi-agent clinical training platform. <b>Four LangGraph persona agents</b>, each with a dedicated retriever, call <code>search_case_knowledge</code> and <code>web_search</code> as tools on demand. A <code>ScopeAwareReferral</code> schema makes scope of practice a structured output for handoffs, not a prompt warning.
      <br/><br/>
      <img src="https://img.shields.io/badge/LangGraph-121212?style=flat-square" /> <img src="https://img.shields.io/badge/Tool--calling%20RAG-2D6A5F?style=flat-square" /> <img src="https://img.shields.io/badge/LLM--as--Judge-4A5568?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Anusha-raju/GearGuidev2">GearGuide</a></h4>
      Graph-grounded RAG for automotive troubleshooting. A <b>Neo4j</b> graph captures part relationships that vector search misses, and <b>hybrid retrieval with re-ranking</b> handles domain terminology for multi-step diagnostic reasoning. Built in <b>48 hours</b> at the DevNetwork AI+ML Hackathon.
      <br/><br/>
      <img src="https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white" /> <img src="https://img.shields.io/badge/Hybrid%20Retrieval-2D6A5F?style=flat-square" /> <img src="https://img.shields.io/badge/LangChain-0A0A0A?style=flat-square" />
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

- **[Support Genie](https://github.com/Anusha-raju/agentic-rag-support)**: privacy-first, fully offline RAG on Llama 3 via Ollama over a hand-written vector store. No API key and no egress, for runbooks and incident history that can't leave the building.
- **[Marketing Incrementality Platform](https://github.com/Anusha-raju/marketing-intelligence-platform)**: causal lift measurement across ~99K customers. Propensity modeling plus IPTW showed the naive campaign lift was overstated by ~2.7×.
- **[Human Activity Recognition](https://github.com/Anusha-raju/Human-Activity-Recognition)**: LRCN-based activity classification from video.
- **[BPE Tokenizer](https://github.com/Anusha-raju/BPE-tokenizer)** · **[Loss Harness](https://github.com/Anusha-raju/loss_harness)**: from-scratch building blocks for LLM training.

</details>

---

### 💼 Experience

<details open>
<summary><b>Instructional Technologist, AI/ML Infrastructure</b> · GWU Data Science · <i>Aug 2026 – Present</i></summary>
<br/>

- Building an AI advising agent on a **two-tier design**: Qwen 3 32B on an EC2 GPU filters, labels and extracts details from ~15,000 crawled university pages, and Claude on AWS Bedrock handles only quality-critical answers.
- Raised course-suggestion **hit@1 0.72 → 0.83** and **recall@10 0.75 → 0.81** with hybrid lexical + semantic ranking fused by reciprocal rank fusion (RRF), plus MMR for diverse alternatives.
- Built an **eval set per component** (172/174 correct on Qwen extraction, hit@1 and nDCG@5 for ranking, 160 unit tests); every ranking change is compared against a baseline before it ships.
- **The LLM extracts, Python computes**: Claude turns bulletin pages into structured requirement files and plain Python runs the degree audit, so every credit total traces to its source.
- Run the **AWS ML environments** (EC2, S3, IAM, cost controls) for graduate capstone teams; containerized workspaces took setup from days to hours.
- Scope and de-risk applied AI capstones with faculty and industry sponsors.

</details>

<details>
<summary><b>Research Assistant</b> · LAiSER, GWU · <i>Feb 2025 – May 2026</i></summary>
<br/>

- Productionized **LLM skill extraction on AWS** with **FAISS search** over 10,000+ job descriptions, mapped to the **ESCO** and **O\*NET** skill taxonomies with a Neo4j graph for cross-taxonomy alignment.
- Shipped **agentic tool-calling workflows** as a **multi-tenant API** (FastAPI, Lambda, SQS, S3, EC2) with Docker and GitHub Actions CI/CD: **3× research throughput**, and time-to-demo from weeks to a live public product.
- Presented the architecture to **150+ attendees at Badge Summit 2025**.

</details>

<details>
<summary><b>Machine Learning Engineer</b> · Ideapoke (now Chesz.ai) · <i>May 2022 – Nov 2023</i></summary>
<br/>

- Raised entity-extraction accuracy **40%** by **fine-tuning a transformer** on domain entities for **Signalz**, which turns news, patents and papers into market and technology signals.
- Cut document-to-signal processing time **60%** by rebuilding preprocessing and **batching transformer inference**.
- Built production **RAG APIs (LangChain + GPT)** that turn unstructured web data into structured output across 30+ industry verticals, replacing brittle rule-based extraction.
- Built a contextual search engine that retrieved on **query intent rather than keyword match**, across 30+ industries.

</details>

---

### 🔧 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,postgres,pytorch,sklearn,fastapi,docker,aws,githubactions,nextjs,react,supabase&perline=12" alt="Core stack" />
</p>

| | |
|---|---|
| **Agents & retrieval** | LangGraph · LangChain · MCP · tool calling · structured outputs · hybrid retrieval (BM25 + dense, RRF, MMR) · Ollama · Neo4j · FAISS · pgvector |
| **Evals & LLMOps** | hit@k · nDCG · recall@k · controlled ablations · baselines · LangSmith · Langfuse · RAGAS · LLM-as-Judge · Pytest |
| **Models & cloud** | Qwen 3 · Llama 3 · Claude (AWS Bedrock) · AWS (EC2 GPU, S3, Lambda, SQS, IAM) · Docker · FastAPI |
| **LLM training & data** | PyTorch · Hugging Face Transformers · fine-tuning · BPE tokenization · data mixtures · fp16/bf16 |
| **Classic ML** | scikit-learn · XGBoost · causal inference (IPTW) |

---

### 🏅 Recognition & education

- 🎤 **Badge Summit 2025**: presented *"Skills Are the Common Language"* to 150+ attendees.
- 🛠 **DevNetwork AI+ML Hackathon 2025**: GearGuide, graph-powered RAG for automotive troubleshooting, in 48 hours.
- 🌍 **UN Open Source Hackathon 2025** · 🎮 **HoyaHacks 2025** (Microsoft track) · 📊 **World Bank DataDive 2024** with DataKind DC
- 🌟 **Global Leaders Scholarship**, GWU (2024–25)
- 🎓 **M.S. Data Science**, George Washington University (2026, GPA 3.91) · **B.E. Computer Science**, VTU Bengaluru
