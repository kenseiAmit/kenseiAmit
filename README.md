<div align="center">
  <a href="https://kenseiamit.github.io">
    <img src="assets/profile-banner.svg" alt="Amit Kumar — Agentic AI, AI Security & Cloud MLOps" width="100%" />
  </a>
  <br/><br/>
  <a href="https://kenseiamit.github.io">
    <img src="assets/live-portfolio-cta.svg" alt="Launch Live Interactive Portfolio Website — kenseiamit.github.io" width="100%" />
  </a>
  <br/><br/>
  <p>
    <b>Portfolio Editions by Domain:</b>
    <a href="https://kenseiamit.github.io/"><code>General Tech &amp; AI ↗</code></a> ·
    <a href="https://kenseiamit.github.io/fintech/"><code>FinTech &amp; Banking ↗</code></a> ·
    <a href="https://kenseiamit.github.io/healthcare/"><code>Healthcare &amp; Biotech ↗</code></a> ·
    <a href="https://kenseiamit.github.io/enterprise/"><code>Enterprise &amp; Retail ↗</code></a>
  </p>
  <a href="https://kenseiamit.github.io"><img src="https://img.shields.io/badge/Personal%20Website-kenseiamit.github.io-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Personal Website"/></a>
  <a href="https://kenseiamit.github.io/blog/agentic-sre/"><img src="https://img.shields.io/badge/Latest%20Essay-Agentic%20SRE-4F46E5?style=for-the-badge&logo=readme&logoColor=white" alt="Latest Essay: Agentic SRE"/></a>
  <a href="https://www.linkedin.com/in/kenseiamit/"><img src="https://img.shields.io/badge/LinkedIn-in%2Fkenseiamit-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://huggingface.co/spaces/kenseiamit/agentops-governance-sandbox"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Live%20HF%20Sandbox-Try%20Zero--Key%20Demo-FFD21E?style=for-the-badge&labelColor=0F172A" alt="Hugging Face Live Demo"/></a>
  <a href="mailto:kenseiamit@gmail.com"><img src="https://img.shields.io/badge/Email-kenseiamit%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <br/><br/>
  <p>
    <img src="https://img.shields.io/badge/Anthropic%20Claude-191919?style=flat-square&logo=anthropic&logoColor=white" alt="Claude"/>
    <img src="https://img.shields.io/badge/Google%20Cloud%20%26%20ADK-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP"/>
    <img src="https://img.shields.io/badge/AWS%20Bedrock%20%26%20Glue-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS"/>
    <img src="https://img.shields.io/badge/Azure%20AI%20%26%20Semantic%20Kernel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure"/>
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
    <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
    <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
    <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/>
    <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  </p>
  <img src="assets/portfolio-demo.svg" alt="Featured Engineering Systems Trace" width="96%" />
</div>

---

### Flagship Production Architectures

| System & Case Study | Architectural Focus & Verified Benchmarks | Stack | CI |
|:---|:---|:---|:---:|
| **[Guarded SalesOps Agent Runtime](https://github.com/kenseiAmit/guarded-salesops-agent-runtime)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/guarded-salesops-agent-runtime/?ed=general) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/guarded-salesops-agent-runtime/business/?ed=general) | Defense-in-depth B2B CRM runtime enforcing pre/post-inference guardrails, AST Python sandboxing, HITL email gates, multi-tenant SQLite isolation, and PII-redacted tracing (`14/14` eval pass, `0` leaks). | `Claude` · `Pydantic` · `AST Sandbox` · `Docker` | [![CI](https://github.com/kenseiAmit/guarded-salesops-agent-runtime/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/guarded-salesops-agent-runtime/actions/workflows/ci.yml) |
| **[Production RAG Gateway & Cost Controls](https://github.com/kenseiAmit/rag-gateway-eval-cost-controls)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/rag-gateway-eval-cost-controls/?ed=general) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/rag-gateway-eval-cost-controls/business/?ed=general) | FastAPI SSE RAG gateway (`235` tests) achieving **`61.9%` tiered-routing cost savings**, **`1.4 ms` Chroma semantic cache hits**, `1.000` RAGAS faithfulness/recall, and Arize Phoenix OTel tracing. | `FastAPI` · `ChromaDB` · `RAGAS` · `Phoenix` | `v1.0.0` |
| **[Multi-Agent Banking System (A2A + LangGraph)](https://github.com/kenseiAmit/multi-agent-banking-system)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/multi-agent-banking-system/?ed=fintech) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/multi-agent-banking-system/business/?ed=fintech) | Decoupled retail banking microservices (`manager`, `deposit`, `loan`) over A2A JSON-RPC + MCP SQL Toolbox, paired with LangGraph and deterministic underwriting math (`18/18` A2A pass). | `Google ADK` · `A2A` · `LangGraph` · `MCP` | [![CI](https://github.com/kenseiAmit/multi-agent-banking-system/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/multi-agent-banking-system/actions/workflows/ci.yml) |
| **[VoxCoach: 4-Modality Coaching & Guardrail Simulator](https://github.com/kenseiAmit/voxcoach-multimodal-coaching-simulator)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/voxcoach-multimodal-coaching-simulator/?ed=general) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/voxcoach-multimodal-coaching-simulator/business/?ed=general) | Zero-trust 4-modality (`Text`, `Image`, `Audio` ASR+PII, `Video`) simulator with `HTTPBearer` FastAPI guardrails, `Pydantic AI`, `Gemini 2.5`, Gradio 5, and Arize Phoenix OTel traces (`55/55` CI). | `Pydantic AI` · `Gemini 2.5` · `FastAPI` · `Phoenix` | [![CI](https://github.com/kenseiAmit/voxcoach-multimodal-coaching-simulator/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/voxcoach-multimodal-coaching-simulator/actions/workflows/ci.yml) |
| **[PulmoScan: Hardware-Aware Medical Vision & ONNX](https://github.com/kenseiAmit/pulmoscan-hardware-aware-onnx-radiology)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/pulmoscan-hardware-aware-onnx-radiology/?ed=healthcare) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/pulmoscan-hardware-aware-onnx-radiology/business/?ed=healthcare) | Hardware-aware pediatric chest X-ray CNN (`-98.46%` FLOPs, `2.77 MB` FP16 ONNX, `0.828 ms` `BS=1`, `27,295 sps` `BS=64`, `98.97%` clinical sensitivity, `5/5` SLAs met). | `PyTorch` · `ONNX FP16` · `Triton` · `OpenVINO` | [![CI](https://github.com/kenseiAmit/pulmoscan-hardware-aware-onnx-radiology/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/pulmoscan-hardware-aware-onnx-radiology/actions/workflows/ci.yml) |
| **[PulseWire: Llama-3.2 Inference Acceleration Suite](https://github.com/kenseiAmit/pulsewire-llm-inference-acceleration-engine)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/pulsewire-llm-inference-acceleration-engine/?ed=general) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/pulsewire-llm-inference-acceleration-engine/business/?ed=general) | 9-stage `Llama-3.2` (`1B` & `3B`) acceleration engine (`-32.2%` P99 KV-cache, `-56.4%` NF4 peak VRAM, `94.11 tok/s` DeepSpeed TP, lossless `3B+1B` speculative decoding). | `PyTorch` · `DeepSpeed` · `NF4` · `Speculative` | [![CI](https://github.com/kenseiAmit/pulsewire-llm-inference-acceleration-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/pulsewire-llm-inference-acceleration-engine/actions/workflows/ci.yml) |
| **[VeriCount: GRPO Verifiable-Reward Reasoning RL](https://github.com/kenseiAmit/vericount-grpo-verifiable-reasoning-rl)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/vericount-grpo-verifiable-reasoning-rl/?ed=general) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/vericount-grpo-verifiable-reasoning-rl/business/?ed=general) | Reinforcement Learning with Verifiable Rewards (`GRPO`) on `Qwen2.5-3B` using Unsloth 4-bit `QLoRA`, `vLLM` rollouts, and 5 deterministic rewards (`68.6% -> 92.3%` accuracy, `KL=0.203`). | `Qwen2.5-3B` · `QLoRA` · `vLLM` · `TRL GRPO` | [![CI](https://github.com/kenseiAmit/vericount-grpo-verifiable-reasoning-rl/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/vericount-grpo-verifiable-reasoning-rl/actions/workflows/ci.yml) |
| **[TRACE: FinCEN AML & SAR Engine](https://github.com/kenseiAmit/trace-aml-sar-compliance-engine)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/trace-aml-sar-compliance-engine/?ed=fintech) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/trace-aml-sar-compliance-engine/business/?ed=fintech) | Two-stage AML investigation & FinCEN SAR synthesis (`31/31` tests, **`50%` HITL stage-2 compute avoidance**, regex-bounded statutory citations, SHA-256 JSONL audit logs). | `OpenAI` · `Pydantic v2` · `CoT / ReACT` · `SHA-256` | [![CI](https://github.com/kenseiAmit/trace-aml-sar-compliance-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/trace-aml-sar-compliance-engine/actions/workflows/ci.yml) |
| **[CarePulse: Clinical AI Fairness & EU AI Act](https://github.com/kenseiAmit/clinical-ai-governance-fairness-audit)**<br/>[`Tech Case Study ↗`](https://kenseiamit.github.io/projects/clinical-ai-governance-fairness-audit/?ed=healthcare) · [`Business Value & ROI ↗`](https://kenseiamit.github.io/projects/clinical-ai-governance-fairness-audit/business/?ed=healthcare) | Intersectional clinical ML fairness & EU AI Act Annex III portfolio (`34/34` tests): TreeSHAP proxy bias proof and counterfactual retraining (**`-31.4 pp` FNR gap cut**). | `Scikit-Learn` · `TreeSHAP` · `EU AI Act` | [![CI](https://github.com/kenseiAmit/clinical-ai-governance-fairness-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/kenseiAmit/clinical-ai-governance-fairness-audit/actions/workflows/ci.yml) |

---

### Core Technical Stack

- **Agentic AI & Protocols:** Anthropic Claude & Agent SDK · Google ADK · LangGraph / LangChain · Microsoft Semantic Kernel · LlamaIndex · PydanticAI · MCP · A2A JSON-RPC
- **AI Security, Eval & LLMOps:** RAGAS · Arize Phoenix (OpenTelemetry) · AWS Bedrock Guardrails · LLM Guard / Presidio · PyTorch Adversarial ML · TreeSHAP · STRIDE-ML · EU AI Act GRC
- **GPU Serving, Data & MLOps:** Python · TypeScript · PyTorch · DeepSpeed · vLLM · ONNX Runtime · OpenVINO · FastAPI · MLflow · DVC · ChromaDB · Docker · AWS · GCP · Azure
- **Healthcare, FinTech & Regulated Systems:** `pydicom` · `nibabel` · Orthanc PACS · `openFDA FAERS` · PubMed / ClinVar / ChEMBL · FinCEN BSA/SAR · SWIFT MT103 / ISO 9362 · FDA 510(k) SaMD
