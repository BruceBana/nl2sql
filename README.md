# NL-to-SQL: does QLoRA fine-tuning beat a strong zero-shot baseline?

This project fine-tunes **Qwen2.5-Coder-7B-Instruct** with **QLoRA** on the [Spider](https://yale-lily.github.io/spider) text-to-SQL benchmark, and asks whether fine-tuning beats the model's zero-shot performance.

Short answer: only slightly, and not by a statistically significant margin. The model starts strong, and the error analysis shows fine-tuning both fixed real mistakes and introduced new ones.

## Results

Execution accuracy on Spider dev (1,034 questions), evaluated once with the selected checkpoint:

| Model | Execution accuracy | Correct |
|---|---|---|
| Zero-shot | 79.5% | 822 |
| QLoRA fine-tuned | 80.9% | 836 |

- On the 108 questions where the two models disagree, fine-tuning fixed 61 and broke 47.
- A paired sign test on those 108 gives **p ≈ 0.21**, so the +14 gain is not significant at 0.05.

## Method

**Evaluation.** Execution accuracy: each predicted query and each gold query are run against the SQLite database (read-only, with a timeout), and the results are compared.
- Column order is ignored.
- Row order is ignored unless the gold query uses `ORDER BY`.
- Duplicates count.
- Floats are rounded.

**Baseline first.** The zero-shot model was measured before any training, using the same prompt function that the fine-tuned model uses, so the comparison only changes the weights.

**Schema format.** DDL (`CREATE TABLE`) and compact (`table(col1, col2)`) schemas were compared on 500 train questions: 85.0% vs 82.4% (p ≈ 0.06). DDL was kept. This was decided on train, not dev.

**Fine-tuning.**
- QLoRA: the base model is quantised to 4-bit (NF4) and frozen, and LoRA adapters are trained in bf16
- Rank 16, alpha 32, on all seven linear layers (q, k, v, o, gate, up, down): about 40M trainable parameters (0.53%)
- Loss on the SQL completion only; effective batch 16 (4 × 4 gradient accumulation); learning rate 2e-4 with cosine decay; 1 epoch
- 57 minutes on one RTX 5080, 12.2 GB peak memory

**Validation and checkpoint choice.** Nine training databases (368 questions) were held out as a validation split. Holding out whole databases, not just questions, means validation measures performance on unseen schemas, which is what dev tests. The checkpoint rule was fixed in advance: use the final adapter unless an earlier checkpoint beats it on validation by more than noise. Dev was used once, for the final number, and never for any decision.

## Error analysis

All 108 disagreements were categorised by hand.

- **Real improvements (51 of 61 fixes):** using the right tables, including link tables zero-shot skipped; expressing "both", "either" and "not" with `INTERSECT`, `UNION` and `EXCEPT`; grouping by id instead of name.
- **Fixes that don't count:** 10 came from matching Spider's conventions, lucky tie-breaks under `ORDER BY ... LIMIT`, or a false positive.
- **New mistakes:** 17 queries that used to run no longer do, mostly because of invented column names (e.g. `pet_type` for `PetType`), and 5 more invent a value (`'Yes'` where the data stores `'T'`). One hypothesis: the model learned Spider's style and sometimes writes the names it expects, not the names in the schema. This was not tested.

Setting aside conventions, luck and false positives, the real net gain is roughly +8, still within noise.

## Limitations

- Each query runs on one database, so two wrong queries that both return nothing count as a match. Spider's test-suite metric addresses this.
- Ties under `ORDER BY ... LIMIT` can make a correct query look wrong or a wrong one look right.
- Spider questions are often paraphrases of each other, so they aren't fully independent.
- One training run with one seed; 4-bit only.
- Column values are not included in the prompt, which likely causes the invented-value errors.

## Next steps

1. Add sampled column values to the prompt, aimed at the invented-value errors.
2. Evaluate with Spider's official test-suite metric.
3. Repeat training across several seeds to measure run-to-run variance.

## Reproduce

Environment: WSL2 (Ubuntu 24.04), Python 3.12 managed with `uv`, PyTorch (CUDA 13.0), transformers, peft, trl, bitsandbytes. Spider 1.0 goes under `data/`.

```bash
uv sync
uv run pytest

# Zero-shot baseline on dev
uv run python scripts/run_eval.py --split dev --name dev_zero_shot

# Train
uv run python scripts/train.py   # CHECK: training script name and arguments

# Fine-tuned model on dev
uv run python scripts/run_eval.py --split dev --adapter checkpoints/qlora_r16/final

# Paired comparison and disagreement report
uv run python scripts/compare_runs.py results/dev_zero_shot.jsonl results/dev_qlora_r16_final.jsonl
uv run python scripts/diff_runs.py results/dev_zero_shot.jsonl results/dev_qlora_r16_final.jsonl --out results/dev_diff.md
```
