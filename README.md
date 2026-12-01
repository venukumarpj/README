# Milestone 4 — Docker, Question Feeding, Copilot Tuning and README

**Project:** FreightQuote AI — Agentic AI for Maritime Freight Pricing and Route Optimization  
**Programme:** Infosys Springboard Internship 7.0 · Batch 4  
**Mentor:** Mohamedsipli M.

> This document follows the uploaded *Milestone 4 Instructions* (4 pages). Fill in all `TODO` fields using actual project files and test evidence before submission. Do not invent measured performance values.

## Milestone 4 deliverables

| Deliverable | Required evidence | Status |
|---|---|---|
| Docker for the whole project | `docker compose up` starts the application; hardware-aware FULL/LITE/OFF modes | TODO |
| Feed 200+ unanswered questions | Admin → Teach Copilot / Knowledge base; exported `taught_questions.csv` | TODO |
| Fine-tune AI Copilot | Before/after answer rate; 20 spot checks; all three modes tested | TODO |
| 8-slide presentation | PPTX and PDF, title through thank-you | TODO |
| READMEs and GitHub submission | Root README, this README, screenshots, requirements and team details | TODO |

## 1. Docker setup

### Required files
```text
Dockerfile
docker-compose.yml
docker-compose.gpu.yml
entrypoint.sh
.env.example
requirements.txt
.dockerignore
```

### Runtime modes

| Mode | Hardware target in the brief | Expected behavior |
|---|---|---|
| FULL | NVIDIA GPU with 12 GB or more | Qwen language model and NLLB-200 translation model in 16-bit |
| LITE | NVIDIA GPU with 4–8 GB, or CPU with 16 GB RAM | Quantized language model; translation quantized or disabled on CPU |
| OFF | No GPU and less than 16 GB RAM, or CPU too slow for a 3B model | Both models disabled; SQL, knowledge-base RAG and taught answers remain available |

These are the hardware/mode targets in the instructions. Confirm what the team's actual implementation supports.

### Environment configuration
Create a local `.env` from `.env.example` and populate secrets locally. Never commit `.env`.

Document the variables actually used by the application:
```dotenv
APP_KIND=<TODO>
AI_MODE=auto
APP_DATA_DIR=/data
# Add only the real variable names from the application.
```

### Run commands
CPU / automatic mode:
```bash
docker compose up -d --build
```

GPU mode (where NVIDIA Docker support is configured):
```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

Inspect the running service:
```bash
docker compose ps
docker compose logs -f
docker stats
```

Open `http://localhost:8000` if port 8000 is configured. The brief asks for an Admin → System check showing the selected mode, model, and device, and a health check at `/api/health`.

Stop containers while preserving named-volume data:
```bash
docker compose down
```

Remove containers and named-volume data (destructive):
```bash
docker compose down --volumes
```

### Docker validation results

| Test | Result / evidence |
|---|---|
| CPU / OFF startup | TODO |
| LITE startup | TODO |
| FULL startup | TODO |
| `/api/health` health check | TODO |
| Admin System check shows mode/model/device | TODO |
| Logs show no startup failure | TODO |
| Data persists after `docker compose down` | TODO |

## 2. Copilot question feeding

The instructions require **200 or more distinct unanswered questions**. Their topic minimums add up to 220:

| Topic | Minimum |
|---|---:|
| Incoterms | 25 |
| Customs and HS codes | 25 |
| Shipping documents | 20 |
| Container and cargo types | 20 |
| Freight rates and surcharges | 25 |
| Demurrage and detention | 15 |
| Ports and congestion | 20 |
| Weather and route risk | 20 |
| Marine insurance | 15 |
| Trade finance | 15 |
| App and KPI definitions | 20 |
| **Total** | **220** |

### Feeding workflow
1. Find questions the current Copilot cannot answer accurately.
2. Use Admin → Teach Copilot or AI Copilot → Knowledge base.
3. For definition/topic questions, add a concise correct answer (1–3 sentences) and keywords.
4. Alternatively, import a CSV with `question,answer,keywords` columns.
5. Add larger reference topics as documents or website sources where appropriate.
6. For live-number questions, use the application's SQL intent/synonym handling rather than teaching a static number.
7. Ask each question again and check the response.
8. Export `taught_questions.csv` and commit it if it contains no secrets or sensitive information.

### Question-feeding results

| Topic | Target | Actual taught | Verified |
|---|---:|---:|---|
| Incoterms | 25 | TODO | TODO |
| Customs and HS codes | 25 | TODO | TODO |
| Shipping documents | 20 | TODO | TODO |
| Container and cargo types | 20 | TODO | TODO |
| Freight rates and surcharges | 25 | TODO | TODO |
| Demurrage and detention | 15 | TODO | TODO |
| Ports and congestion | 20 | TODO | TODO |
| Weather and route risk | 20 | TODO | TODO |
| Marine insurance | 15 | TODO | TODO |
| Trade finance | 15 | TODO | TODO |
| App and KPI definitions | 20 | TODO | TODO |
| **Total** | **220** | **TODO** | **TODO** |

## 3. AI Copilot tuning and evaluation

### Before tuning
Run the question set using “Test them now”. Record the answer rate and the number of “Weak match” answers from Admin → Copilot insights.

- Questions tested: TODO
- Answer rate before tuning: TODO
- Weak matches before tuning: TODO

### Tuning actions
For wrong or weak answers, document the actual correction: improved taught answer/keywords, missing knowledge-base document, new intent in `copilot_pro.py`, or synonym in `qa.py`.

| Question / topic | What went wrong | What was changed | Verified result |
|---|---|---|---|
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |

### After tuning
- Questions tested: TODO
- Answer rate after tuning: TODO
- Weak matches after tuning: TODO
- Target answer rate in the brief: **90% or more**
- 20 spot checks passed: TODO

### Answer quality checklist
- Short, relevant answers with numbered points where useful.
- `[1]`, `[2]` references and a Sources list when sources are used.
- No unrelated tables for knowledge questions.
- No broken or repeated text.
- No unsupported figures; live numerical answers must come from application data.
- Copilot responds “I do not know” when the evidence is insufficient.

### Feature checks
| Feature | Evidence / result |
|---|---|
| Typo repair | TODO |
| Follow-up question (for example, “and last week?”) | TODO |
| Chart on request | TODO |
| Small talk | TODO |
| Hindi / other-language question (when translation model is enabled) | TODO |

## 4. FULL / LITE / OFF performance

Run the same test questions in each mode. Record actual measurements from the test run; do not estimate.

| Metric | FULL | LITE | OFF |
|---|---:|---:|---:|
| Model load time | TODO | TODO | TODO |
| Memory usage | TODO | TODO | TODO |
| Average seconds per answer | TODO | TODO | TODO |
| Tokens per second (where applicable) | TODO | TODO | N/A or TODO |
| Test questions completed | TODO | TODO | TODO |
| Crashes / errors | TODO | TODO | TODO |

The brief asks for the same 20 questions to be tested in all three modes and for all modes to work without crashing. OFF mode should continue to answer from SQL, RAG and taught answers, while making clear that language/translation models are disabled.

## 5. Eight-slide presentation

Commit both the PowerPoint and PDF copy.

| Slide | Required content |
|---:|---|
| 1 | Title, project name, team, batch, mentor, date |
| 2 | Problem statement and one verified data point |
| 3 | Solution and architecture diagram |
| 4 | Tech stack and why each technology is used |
| 5 | AI Copilot layers, 200+ taught questions, before/after answer rate and screenshot |
| 6 | AI agents, fleet watchers, quote approval step and simulator screenshot |
| 7 | Three challenges with causes/fixes and three future steps |
| 8 | Thank you, team, mentor, GitHub link and questions |

Presentation rules from the brief: 16:9, at least 24 pt text, at most 6 lines per slide, one picture or diagram per slide, and original project screenshots.

- PPTX path: `TODO`
- PDF path: `TODO`

## 6. Screenshots checklist

Save image files in `screenshots/` and embed each one in this README with a caption.

| Required screenshot | File path |
|---|---|
| Login, register, profile, refused (403) action | TODO |
| Home dashboard | TODO |
| Every menu page (Quote desk, Route, Pricing, Weather, Customs, Carriers, Live track, Data Feeder, etc.) | TODO |
| Every agent run and its Simulator tab | TODO |
| Actions, approvals and audit log | TODO |
| Admin dashboard, System check, roles and access | TODO |
| Teach Copilot (200/200) and Copilot insights | TODO |
| Copilot SQL answer with chart | TODO |
| Copilot answer with sources | TODO |
| Taught answer | TODO |
| “I do not know” answer | TODO |
| Translated question | TODO |
| Knowledge base documents and chunks | TODO |
| Docker `compose ps`, images, FULL/LITE/OFF System check, `docker stats` | TODO |

Embed images like this after the screenshot files are added:
```markdown
### Admin — System check
![Admin System check](screenshots/system-check.png)
```

## 7. requirements.txt

The instructions require exact pinned versions from the working environment (`pip freeze`), with unused packages removed. Do not copy unpinned package names into the final requirements file.

Package groups identified in the brief:

| Group | Packages to verify against actual imports |
|---|---|
| Web and security | fastapi, uvicorn, PyJWT, python-multipart, requests |
| Data and ML | pandas, numpy, scipy, scikit-learn |
| Agents | langgraph |
| AI models and RAG | torch, transformers, accelerate, sentence-transformers, sentencepiece, huggingface_hub, langdetect |
| GPU / CPU quantization | bitsandbytes, llama-cpp-python; optional optimum[openvino] |
| Documents and charts | pdfplumber, reportlab, matplotlib |

The brief notes BM25 is built into the app and says to include `faiss-cpu` only if the RAG notebook uses it. Confirm dependencies and exact versions from the project's actual environment.

## 8. GitHub submission checklist

- [ ] Root `README.md` updated.
- [ ] `Milestone4/README.md` updated.
- [ ] `Dockerfile`, Compose files, `entrypoint.sh`, `.env.example`, `.dockerignore` included if implemented.
- [ ] `requirements.txt` contains exact pinned versions.
- [ ] `taught_questions.csv` included and verified.
- [ ] Final PPTX and PDF included.
- [ ] Every required screenshot committed and embedded with a caption.
- [ ] No keys, tokens, passwords, real credentials, `.env`, or `.db` files committed.
- [ ] Notebook outputs are clear and no private data is exposed.
- [ ] Changes pushed before the evaluation slot.

## References
- Infosys Springboard Internship 7.0, Batch 4 — *Milestone 4: Docker, Question Feeding, Copilot Tuning, Presentation and README* (team-provided instructions).
- Docker tutorial: https://docs.google.com/document/d/1sJu6qCgJq0rgyOhEFHLMmMmNNaCHtbOFDG1kR5LCGK0/edit?usp=sharing
- GPU quantization optimization: https://colab.research.google.com/drive/13QO3o9gZVaD2eHvDuyMw0wfVLol0JBLM?usp=sharing
- CPU quantization optimization: https://colab.research.google.com/drive/11dVT8Epkaf7hi2ZV7Nix-sx5wNDUCuXc?usp=sharing
- Final app reference code: https://colab.research.google.com/drive/1ID_86x_qofM3E4bwViltKW44vqQbmgPY?usp=sharing
- Project explanation document: https://docs.google.com/document/d/1lP9qhw5fVSkO_rZVBBS5KRDy-MSR1wXgKxkVKOpIRDs/edit?usp=sharing
