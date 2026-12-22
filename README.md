# Neutron_Star-Smarty_Pints-
# Genesis 2.0 - Neutron Star: Tiny LLM

CEV x ACM SVNIT. Train three small language models (one per dataset) that answer
questions **offline, closed-book**, using knowledge stored in their weights.

**Team:** (fill in)  |  **Mentor:** (fill in)  |  **Repo status:** Week 1 in progress

---

## 1. The task in simple words
Teach a small model facts from a fictional dataset so it can answer questions
**without seeing the source documents**. We build three independent students:

| Dataset | Name | Notes |
|---------|------|-------|
| A | FictionalQA | Fictional events written in different styles; repeated facts and paraphrases |
| B | RepLiQA | Longer fictional documents; 5 questions per document, ~20% unanswerable |
| C | Genesis Knowledge Corpus | Connected fictional world; released later by organizers |

**Final deliverables:** three compressed models, a local application, a reproducible research report.
**Rubric:** 60 knowledge, 10 compression, 10 inference, 15 research, 5 app. No viva.

## 2. Hard constraints (per deployed student)
| Item | Limit |
|------|-------|
| Learned parameters | at most 500 million, including any unmerged adapters |
| Model file size | at most 600 MB (600,000,000 bytes), quantized GGUF or ONNX. Merged adapters count |
| Peak CPU RAM | at most 1.75 GiB (1,792 MiB) per student, loading through generation |
| Inference | CPU-only and offline. **No** source documents, retrieval, teacher, external tools, answer lookup |

Only one student is loaded at a time. Count real model files, not ZIPs.

## 3. Rules we follow
- Use only the **official organizer data**. No independently downloaded copies of public benchmarks (public copies are for practice only until confirmed).
- Never train on held-out questions. Never use evaluation QA pairs to generate training data.
- Each student learns only its own dataset. No sharing of dataset-trained weights, adapters or examples between students.
- Declare the exact model revision (commit hash) and get mentor approval before training.
- Teacher: only the common approved teacher (proposed Qwen2.5-7B-Instruct) and released teacher outputs.
- Training-token budget (proposed, whole event): A 10M, B 15M, C 35M student tokens (60M total); up to 2M teacher tokens per team. Log every run, including failed ones.
- If a resource is not released yet: mark it **pending** and tell the mentor. Never substitute unofficial data.

## 4. Setup
```
git clone <this repo>
cd <repo folder>
python -m venv .venv
.venv\Scripts\activate            # Windows   (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
python src/infer.py               # local inference check
```
Use Python 3.11 or 3.12 if the newest Python has install problems.

### Environment record (fill in)
- Python / OS:
- Hardware (CPU, RAM, GPU or Colab/Kaggle):
- Random seed: 42
- Libraries: see `requirements.txt` (generated with `pip freeze`)
- Approved student model + revision hash:

## 5. Repository layout
```
src/        code: infer.py now; data loading, eval, training, export added over time
configs/    model and training configs (small text files, committed)
data/       A_fictionalqa / B_repliqa / C_genesis   (not committed)
models/     checkpoints and adapters                (not committed)
results/    saved predictions and scores            (committed, small files)
reports/    exploration notes, research plans, final report
docs/       task notes and checklists
logs/       RESOURCE_LOG.md and training logs
CHECKS.md   independent verification by teammates
TEAM.md     roles
```

## 6. Progress tracker
| Week | Goal | Status |
|------|------|--------|
| 1 | Setup, dataset exploration, evaluation script, baseline, one small SFT experiment, research plan | in progress |
| 2 | Knowledge acquisition: standard SFT baselines, train all three students (teacher-assisted) | not started |
| 3-4 | Details to be released by organizers | pending |

### Week 1 checkpoints
| Checkpoint | Evidence | Done? |
|-----------|----------|-------|
| M1 (Day 2) | repo, roles, reproducible environment, candidate model, local inference run | [ ] |
| M2 (Day 4) | dataset notes, tokenizer stats, eval script, base-model results | [ ] |
| M3 (Day 7) | base results for all released datasets, one small SFT run, before/after, failures, research plan | [ ] |

## 7. How to reproduce results
List the exact commands per result here, newest last (example):
1. `python src/infer.py`

## 8. Commands cheat sheet
```
git pull                         # get teammates' changes before working
git add .  &&  git commit -m "message"
git push origin main
pip freeze > requirements.txt    # after installing new libraries
```
