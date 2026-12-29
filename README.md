# AI Competitions · Results and Method Notes

**Zindi · Tianchi · Heywhale** — data science / machine learning / applied AI work on real competition problems.  
Principle: **for ongoing competitions, only method summaries and scores are published — no code, data, or submission files**; completed projects put their reproducible parts in separate repositories.

![zindi](https://img.shields.io/badge/platform-Zindi-2f6f4e) ![tianchi](https://img.shields.io/badge/platform-Tianchi-ff6a00) ![status](https://img.shields.io/badge/status-6%20competitions%20%2B%201%20benchmark-1f6feb)

[**English**](README.md) · [简体中文](README.zh-CN.md)

---

## 1. Competition summary

| Competition | Platform / organizer | Task | Result | Status |
|---|---|---|---|---|
| **AMD Global Physical AI · Behavioral Safety** | Zindi · AMD | Safety risk around a robot: 3 actions × 3 horizons = 9 probabilities | Public LB **0.8505** | 🟢 Ongoing |
| **TelcoRetrieve Challenge** | Zindi · ITU × GSMA | 3GPP Rel-19 specification retrieval QA (multiple choice / true-false) | Public Score **0.9281** (acc **97%** · TE 83.0%) | 🟢 Ongoing |
| **AI4E 2026 · CAD2BIM** | Tianchi · International Engineering Intelligence Competition | Rebuild building IFC models from CAD drawings (DXF) | Online **80.44** (V22) | 🟢 Ongoing |
| **AI4E 2026 · PNG2SVG** | Tianchi · International Engineering Intelligence Competition | Engineering drawing PNG → semantic SVG | Online **72.62** · rank **#78** | 🟢 Ongoing |
| [**GenAI for Good: Cities Edition**](https://zindi.world/competitions/GenAI-for-Good-Challenge) | Zindi · IEEE Humanitarian Technologies × UNDP | 600 municipal questions + verifiable evidence locators | **600/600** questions · **1,886** evidence rows · **149** source files cited | ✅ Finished |
| **Financial Stress Prediction** | Zindi | Probability prediction of financial stress (0–1) | Public LB **0.7445** · team best **0.7464** (public #4 snapshot) | ✅ Finished |
| **Autonomous Data Science Competition · READMIT-30** | Heywhale · Tsinghua University Database Group, Prof. Guoliang Li's team | 30-day readmission risk stratification under fixed follow-up capacity | Task definition + dataset + solution baseline packages (v1.0) | ✅ Delivered |

> All numbers are from local project logs; ongoing-competition results are the most recent recorded values (AMD 2026-11-22, TelcoRetrieve 2026-12-24, CAD2BIM 2026-12-28).

### 1.1 How to read the results (rank, baseline, attribution)

| Competition | Result recorded | Rank recorded | Public baseline recorded | Attribution |
|---|---|---|---|---|
| Financial Stress Prediction | Personal 0.7445 · team best 0.7464 | Team public **#4** snapshot (0.7464) | Not recorded in local logs | Team result; team best not claimed as individual score |
| TelcoRetrieve | Public 0.9281 · acc 97% · TE 83.037% (v23) | Not recorded | Not recorded | Team/entry snapshot; no individual attribution claim |
| AMD Physical AI | Public LB 0.8505 | Not recorded | Not recorded | Team/entry snapshot; no individual attribution claim |
| CAD2BIM | Online 80.44 (V22) | Not recorded | Not recorded | Team/entry snapshot; no individual attribution claim |
| PNG2SVG | Online 72.62 · rank **#78** | **#78** (total teams not recorded; early record, not re-verified) | Not recorded | Team/entry snapshot; no individual attribution claim |
| GenAI for Good: Cities | 600/600 questions · 1,886 evidence rows | Not a leaderboard score in local logs | N/A (coverage metrics) | Team submission; v19 teammate score explicitly not claimed |

This table is deliberately explicit about missing metadata: where a rank, baseline, or per-member contribution is not recorded in local logs, it is left blank rather than estimated.

---

## 2. Ongoing competitions · method summaries

### 2.1 AMD Global Physical AI · Behavioral Safety

- **Task:** given 9 frames of RGB-D observations and robot telemetry, predict safety-event probabilities for three actions (forward / slow / stop) × three horizons (1 / 2 / 3 s); score = `1 − mean(9 RMSE columns)`.
- **Method:** official 864 training episodes + additional data generated with the official Habitat simulator; masked geometric / motion / temporal features from depth maps, camera poses, and telemetry; an ensemble of tree models (ExtraTrees) and deep CNNs, with per-column calibration and fusion.
- **Result:** Public LB **0.8505** (local record, 2026-11-22).
- **Compliance:** method and score only; code, features, and submission files are not public.

### 2.2 TelcoRetrieve Challenge

- **Task:** answer questions from 3GPP Rel-19 specifications using only the specified Gemma 3n E4B model and OTel-Embedding / OTel-Reranker, under prompt-length limits; score = `0.7 × Accuracy + 0.3 × TokenEfficiency`.
- **Method:** filter documents by specification number in the question; FTS5 BM25 retrieves top-60 → OTel-Reranker reranks top-8 → compress evidence to about 90 tokens → Gemma 3n E4B answers from first-token probabilities over options.
- **Result:** v23 Public Score **0.928111015**, **97%** accuracy on the 100 public questions, Token Efficiency **0.8304**.
- **Compliance:** method and score only; code, data, and submissions are not public.

### 2.3 Tianchi AI4E · CAD2BIM

- **Task:** rebuild building IFC models (IFC2X3 / IFC4) from each problem's architecture.dxf / structure.dxf; eight component classes (beams, slabs and foundations, columns, walls, doors, windows and curtain walls, stairs and landings, railings) scored with equal weight.
- **Method:** parse CAD layers and entities; map walls / columns / beams / slabs / doors-windows / stairs / railings to extruded IFC solids; use generalizable geometric and layer rules to repair window-frame gaps, shallow-foundation wall extensions, isolated stair railings, and sloped handrail merges — without hard-coding by problem ID.
- **Result:** V22 online **80.44** (2026-12-28).
- **Compliance:** method and score only; code, data, and submissions are not public.

### 2.4 Tianchi AI4E · PNG2SVG

- **Task:** convert engineering drawing PNGs into semantic SVG.
- **Method:** drawing preprocessing → line / geometric primitive detection → semantic classification and vector reconstruction.
- **Result:** online **72.62**, rank **#78**.
- **Compliance:** method and score only; code, data, and submissions are not public.

---

## 3. Finished / delivered · reproducible repositories

| Project | What was done | Result | Repository |
|---|---|---|---|
| **GenAI for Good: Cities** | 188 source files → source profiles → 63 source packets → 85 work chunks answered in parallel; evidence locators and consistency QA | 600/600 questions · 1,886 evidence rows (3.14/question, 79% with quotations) · 149 source files · 0 questions with unsupported numbers | [zindi-genai-for-good-cities](https://github.com/lgdlxh/zindi-genai-for-good-cities) |
| **Financial Stress Prediction** | Seven-factor structural baseline → structural probit + finite-cohort marginal probability → transaction residual correction; final lock CX22 + B38 | Public LB 0.7445; team best 0.7464 (public #4 snapshot) | [zindi-financial-stress-prediction](https://github.com/lgdlxh/zindi-financial-stress-prediction) |
| **READMIT-30** | Task definition / dataset / solution baseline packages; patient-isolated 60/20/20 split, fixed capacity K = 2,008 | Main baseline AUPRC 0.2181 · Recall@10% 0.2228 · Brier Skill 0.0407 | [readmit-30](https://github.com/lgdlxh/readmit-30) |

---

## 4. Contributions and evidence boundary

- **Team entries vs individual work:** the competition results above are team-level snapshots recorded in local logs; exact per-member contribution is not preserved in those logs, so this page does not assign individual credit. Personal scores are only stated where explicitly recorded (Financial Stress 0.7445).
- **Ongoing competitions:** official rules usually forbid publishing code or test data; this page keeps only method summaries and recorded scores, without reconstructing implementation details.
- **Scores are snapshots:** historical results follow the platform pages at the time; reruns may differ slightly with environment and random seeds.
- **No invented baselines or ranks:** where a baseline, total team count, or rank is not in local logs, it is left unstated rather than guessed.

## 5. Links

- Profile: [@lgdlxh](https://github.com/lgdlxh)
- Personal site: [lgdlxh.github.io](https://lgdlxh.github.io)
- Mini game: [2048-minimal](https://lgdlxh.github.io/2048-minimal/)