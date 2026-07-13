# Hi, I'm Piyush Desai

I build production ML and data systems for an industrial water/sewage treatment plant —
time-series forecasting, statistical anomaly detection, PLC data infrastructure, and
offline RAG tooling for plant operations.

## What I work on

**Real-time monitoring & forecasting**
- Tank inflow monitoring with short-term anomaly detection and a 4-hour-ahead sliding-window
  forecast, using online learning (River) so the model keeps adapting to new data without retraining.
- Statistical level-sensor fault detection across multiple plant tanks — learns each tank's
  normal behavior per pump state and flags stuck, noisy, missing, or physically impossible readings.

**Plant data infrastructure**
- PLC-to-TimescaleDB integration over Modbus TCP, scaled from an initial ~89 monitored
  parameters to 400+.

**Offline LLM / RAG applications**
- A general-purpose multimodal RAG engine (text, tables, images from PDFs) running fully
  offline on local models — no cloud API dependency.
- A productionized version of that engine as a plant-document Q&A chatbot (Next.js + Flask),
  for querying manuals and technical documents.

## Stack
Python · River · TimescaleDB · Modbus/PLC integration · Flask · Next.js · Ollama ·
sentence-transformers · cross-encoder reranking

## GitHub Stats
![Piyush's GitHub stats](https://github-readme-stats.vercel.app/api?username=desaipiyush67-design&show_icons=true&theme=dark)

## Repos
- [multimodel-rag](https://github.com/desaipiyush67-design/multimodel-rag) — offline multimodal RAG engine
- [paryai/plant-document-rag-chatbot](https://github.com/paryai/plant-document-rag-chatbot) — RAG chatbot for plant documents
- [paryai/inflow-prediction-online-learning](https://github.com/paryai/inflow-prediction-online-learning) — real-time inflow monitoring + forecasting
- [paryai/level-sensor-abnormality-detection](https://github.com/paryai/level-sensor-abnormality-detection) — tank sensor fault detection
- [paryai/amr-plc-timescaledb-integration-for-400-parameter](https://github.com/paryai/amr-plc-timescaledb-integration-for-400-parameter) — PLC/TimescaleDB data pipeline
