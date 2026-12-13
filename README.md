# UCU AI 2026 · Homework 4

Technical implementation and reproducibility evidence for Ukrainian grade-5 mathematical reasoning with permitted 4B language models.

Open [Homework_4.ipynb](Homework_4.ipynb) for the complete implementation. The final solution uses **google/gemma-3-4b-it**, its trained LoRA adapter, and validation-selected retrieval-based few-shot prompting. E07 and E12 share the same adapter weights.

[Published adapter on Hugging Face](https://huggingface.co/Marko-Zenon/Gemma-3-4B-IT-Ukrainian-Math-LoRA)

The student independently writes [report.md](report.md). Its current contents are the original template. AI assistance contributed to implementation, debugging, technical documentation and repository auditing. The student should disclose that assistance according to the assignment's disclosure requirements.

## Files

~~~text
Homework_4.ipynb                 canonical implementation and CPU artifact audit
README.md                       technical run instructions
report.md                       student-authored report location
index.html, assets/, .github/    original course Pages implementation
images/                         report image directory
results/
  metrics/                      Kaggle metrics and separate local measurements
  manifests/                    configurations, hashes, provenance and audit
  figures/                      figures regenerated from genuine evidence
  model_card_proposed.txt        local proposal for the published Model Card
  private/kaggle/                ignored row-level evidence and Gemma adapter
  private/local/           ignored link to archived local evidence
submissions/                    ignored final CSVs for manual Kaggle submission
local_archive/                  ignored originals, ZIPs, checkpoints and E10 history
~~~

Only the notebook, technical documentation, compact aggregate evidence and template files are candidates for Git. Competition CSVs, raw predictions, generated training solutions, submissions and model weights are ignored. Public redistribution permission could not be established from the accessible competition page. Keep private evidence in your own storage.

Original notebooks, archives and the downloaded model cache were moved into local_archive after inspection. No original notebook, checkpoint, ZIP or experimental evidence was permanently deleted. [source_inventory.json](results/manifests/source_inventory.json) records their hashes, roles and archive member counts.

## Environment and default execution

The notebook's default flags disable installation, downloads, GPU inference, teacher generation, training and publication. Run all cells to display evidence and run available CPU checks.

Use Python with pandas, NumPy, scikit-learn, matplotlib, nbformat, nbclient, ipykernel and compatible PyTorch. For model stages the tested package pins are

~~~text
transformers==4.57.1
peft==0.17.1
accelerate==1.10.1
bitsandbytes==0.48.1
huggingface_hub==0.35.3
sentencepiece==0.2.1
datasets==4.3.0
~~~

Historical Kaggle measurements used Python 3.13.16, PyTorch 2.11.0+cu130, torchvision 0.26.0+cu130, pandas 2.3.3, NumPy 2.1.3, scikit-learn 1.6.1 and matplotlib 3.10.0 on one Tesla T4. Keep CUDA PyTorch and torchvision matched. See [the recorded environment](results/manifests/kaggle/environment.json). Historical E12 reproduction checks the recorded runtime and float32 compute on T4.

For local artifact review select the project's .venv/bin/python Jupyter kernel. For later local model loading, set HF_HUB_CACHE to local_archive/cache/huggingface/hub before starting the kernel to reuse the retained weights. A public checkout without private data displays aggregate evidence and explains which row-level checks require additional files.

## Competition data

Acquire the official files through the [Kaggle competition](https://www.kaggle.com/competitions/ukrainian-school-math-slm-hw4-ucu-ai-2026). Supply train.csv, test.csv and sample_submission.csv together. Set HW4_DATA_DIR to that directory before starting the kernel if discovery is ambiguous.

The data has 1,526 labeled problems, 29 skills and 3,561 test rows. The fixed skill-stratified seed-42 split contains 1,220 training and 306 validation problems. Split identities, order and training-file checksum are verified against private results/split.json. Its canonical JSON digest is

~~~text
502b51726060bf3f97c4a071de5f8b6611ea1711b6fc312ff4f0d7dbc903e323
~~~

Answers remain strings. Decimal and fraction representations are scored separately. The executor evaluates only model-generated PoT expressions.

## Private evidence and Kaggle recovery

The default evidence root is results/private/kaggle. It contains the original results tree, final Gemma checkpoints/full/distilled files and private submission evidence.

Exact historical row-level evidence is supplied by the repository author through private storage, subject to organizer permission. The preserved local originals are local_archive/hw4_results_final.zip, local_archive/hw4_e12_results.zip, local_archive/hw4_backup.zip and local_archive/hw4_submissions.zip. Their expected file sizes and SHA-256 hashes are listed in source_inventory.json under original_files. A reviewer should request these four files from the author when row-level verification is required.

The final-results ZIP supplies the fixed split, all baseline and E07/E08 prediction batches, original E07 test predictions and the 795 verified teacher solutions. The E12 ZIP supplies its policy, validation gate, retrieval IDs and sparse validation/test predictions. The backup ZIP supplies the original adapter and training metadata. The submissions ZIP supplies the first CSV and its metadata. Default CPU execution reconstructs and verifies both final CSVs after these artifacts and official data are restored.

The published adapter provides the model configuration and weights. Exact historical E12 replay also requires the original verified demonstration pool and cached predictions from the private archives. When those archives are unavailable, the source code and opt-in GPU flags support generating a new run with its own provenance. Aggregate review and the lightweight public-checkout checks use the files already included in Git.

On Kaggle

1. Import Homework_4.ipynb and attach the official competition dataset.
2. For CPU evidence review, attach private extracted artifacts and set HW4_OUTPUT_DIR to the directory containing their results and checkpoints trees. Use a writable copy when attached input files are read-only.
3. Alternatively set HW4_ARCHIVE_DIR to a folder containing hw4_results_final.zip, hw4_e12_results.zip, hw4_backup.zip and hw4_submissions.zip. Set HW4_OUTPUT_DIR to a fresh writable directory and enable RESTORE_ARCHIVES in the utility cell. Restoration rejects unsafe paths, symlinks, duplicate members and conflicting existing files.
4. Place the original submission_2_fewshot.csv in submissions when available. The notebook can reconstruct it from the E12 cache.
5. Run all cells with expensive flags disabled. Existing predictions are checked and metrics recomputed.

Original notebook roles

- notebook5224e9e120.ipynb ran the full Kaggle baselines, teacher generation, Gemma training and adapter validation. Its first test run was incomplete.
- first.ipynb restored the same Gemma adapter, resumed cached test predictions and completed submission_1.csv.
- third.ipynb implemented E12 retrieval, validation selection and the second single-model submission.
- second.ipynb implemented the historical E10 Gemma/Mamay ensemble. It and hw4_ensemble_results.zip are archived and excluded from final inference. E10 permission remains uncertain and its history should be disclosed when required.

The canonical notebook consolidates the first three implementations. Training and E12 retrieval/prompt source digests match their original manifests. Original saved GPU outputs remain in archived notebooks. Canonical saved outputs come from the finalization CPU audit and are labeled accordingly.

## Verified results

All rows below use the same 306 validation IDs. Counts were recomputed from saved predictions.

| Experiment | Model and strategy | Correct | Exact match |
|---|---|---:|---:|
| E01 | Gemma zero-shot | 134 | 43.79% |
| E02 | Gemma CoT | 256 | 83.66% |
| E03 | Gemma PoT | 226 | 73.86% |
| E04 | MamayLM zero-shot | 86 | 28.10% |
| E05 | MamayLM CoT | 239 | 78.10% |
| E06 | MamayLM PoT | 233 | 76.14% |
| E07 | Fine-tuned Gemma CoT | 287 | 93.79% |
| E08 | Fine-tuned Gemma PoT | 201 | 65.69% |
| E12-A | Same Gemma adapter, one retrieved example | 288 | 94.12% |
| E12-B | Same Gemma adapter, three retrieved examples | 285 | 93.14% |

E12 evaluated 58 candidates per configuration and retained E07 for other rows. E12-A corrected five errors and introduced four, leaving 18 errors. E12-B corrected six and introduced eight, leaving 21 errors. The validation gate selected k=1. Net improvement was one problem, or 0.3268 percentage points.

The final test policy reran 679 rows and changed 130 answers relative to E07. Both CSVs have 3,561 unique IDs aligned to sample_submission.csv, exactly id and answer columns, and no missing answers. The leaderboard score requires manual confirmation.

See [final_comparison.csv](results/metrics/final_comparison.csv), [e12_validation.csv](results/metrics/e12_validation.csv) and [artifact_audit.json](results/manifests/artifact_audit.json). Per-skill tables are retained. [local_mamay.csv](results/metrics/local_mamay.csv) contains earlier RTX 3050 measurements with a separate run label. Local and Kaggle rows never mix in model selection. The local archive also contains a completed Gemma zero-shot run and an interrupted Gemma CoT run with 284/306 cached rows. The partial run has no full-validation score.

## Training and E12 configuration

Qwen/Qwen3-4B generated responses only for the 1,220 training rows. Exact final-answer agreement and lightweight explanation checks accepted 795 responses and rejected 425. All 795 accepted responses entered training with assistant-only loss and no overlength exclusions.

QLoRA used NF4 double quantization, rank 16, alpha 32, dropout 0.05, learning rate 2e-4, two epochs, batch size 1, accumulation 16, sequence limit 1,024 and paged AdamW. The run completed 100 optimizer steps with 29,802,496 trainable parameters. Recorded loss was 0.1498844, duration 3,546.97 seconds and peak allocated memory 9.8168 GiB.

E12 fits character TF-IDF n-grams 2–4 with sublinear term frequency on the 795 verified training statements. Retrieval stays within the same skill, excludes identical statements and breaks score ties by ID. Candidates use E07 extraction failures or skills below 90% E07 validation accuracy. The recorded skills are D-MUL10, D-SUB, N-DIVTEST, N-GCD and N-ROUND. Invalid extraction keeps E07.

Generation is greedy, one beam, maximum 320 new tokens and batch size 4 with OOM reduction. See the original [E12 policy](results/manifests/kaggle/e12_policy.json) and [validation gate](results/manifests/kaggle/e12_test_gate.json).

## Published adapter and expensive reproduction

Base revision

~~~text
093f9f388b31de276ce2de164bdc2081324b9767
~~~

Published adapter revision verified on December 12, 2026

~~~text
0c0d263c870dbf1168494fafa4d81eb6baca067f
~~~

SHA-256 over original configuration bytes followed by weight bytes

~~~text
bff7dbb6d4127927640bbd19e1a60582b2b93527a6aa24e797603d81fcf43014
~~~

Enable DOWNLOAD_PUBLISHED_ADAPTER to restore the two pinned files and verify their digest without the original checkpoint archive. Accept the Gemma terms and use cached Hugging Face login or a read-only HF_TOKEN environment variable or Kaggle Secret. Credentials stay outside source and outputs.

For standalone loading, call ensure_published_adapter(), read results/manifests/kaggle/E07.json, and pass that configuration to the model_session context manager. The base processor supplies the official chat template.

For new GPU experiments choose a fresh HW4_OUTPUT_DIR and enable the required flags in notebook order

- RUN_BASELINES
- RUN_TEACHER_GENERATION
- RUN_FINETUNING
- RUN_FINETUNED_EVALUATION
- RUN_TEST_INFERENCE
- RUN_FEWSHOT_VALIDATION
- RUN_FEWSHOT_TEST

E12 requires its E07 predictions and verified training pool. New training can produce different weights. Historical E12 reconstruction verifies the original adapter and frozen policy. Preserve new artifacts separately and assess their own validation results.

PUBLISH_TO_HF is disabled. Remote updates require explicit owner authorization and HF_WRITE_TOKEN. [model_card_proposed.txt](results/model_card_proposed.txt) contains the local E12 addition for review. Remote model files were unchanged during finalization.

## Audit scope and limitations

Row-level checks found no training/validation overlap, teacher access to validation/test rows, or retrieved examples outside training. TF-IDF fits only training statements. Validation labels are used for scores, weak-skill selection and k selection. Test labels are absent. Final inference uses the Gemma adapter alone.

The E12 ZIP records the validation gate at 11:47:18 on December 12 and first test shard at 11:47:54 in the same archive timestamp basis. Code also orders validation before test inference. These records support the saved chronology but cannot establish every action outside saved artifacts.

Repeated validation-based selection creates validation-overfitting risk, distinct from training on validation labels. One additional correct answer is a small measured gain. Teacher answer agreement does not establish every intermediate reasoning step.

The official template README was retrieved and checked. The public competition page returned a JavaScript shell without full rules. No independent official assignment handout was supplied locally. Specific redistribution, ensemble-permission and AI-disclosure terms require manual confirmation, preventing an unconditional compliance claim.

No credentials were found in the scoped scan of original notebooks and outputs, text archive members, reviewable files or reachable historical Git blobs. No GPU experiment was repeated. The approximately 386 MiB file .git/objects/99/tmp_obj_xe8dZr is an incomplete temporary ZIP blob. Its zlib stream is unfinished and it is unreachable from every Git ref. The intended explicit main-to-main push contains the branch history and proposed public files. The temporary file is outside that reachable set. It remains preserved locally. Every reachable blob and proposed public file is below 50 MiB.

## Report, GitHub Pages and submission

The [official template](https://github.com/ucu-ai-course/ucu-ai-hw-template) renders report.md through index.html and assets/js/app.js. Core website and workflow bytes match the initial commit. Navigation, asset paths and the report request were checked. Local preview

~~~bash
python -m http.server 8000 --bind 127.0.0.1
~~~

Open http://127.0.0.1:8000/. The template uses external Markdown, math and highlighting libraries.

The final pre-submission check found an active Deploy report workflow, but its latest run failed at “Check that GitHub Pages is enabled”. The Pages settings API returned HTTP 404. Enable GitHub Actions as the Pages source before expecting a successful deployment. The observed failed run is https://github.com/Marko-Zenon/HW4/actions/runs/48084723262.

After independently completing report.md, review all candidate files and commit/push when ready. In GitHub Settings → Pages set Source to GitHub Actions. Run or rerun Deploy report after pushing to main, verify the report and submit the required Pages/repository link through LMS.

Kaggle uploads and leaderboard-score confirmation are manual. The final file is submissions/submission_2_fewshot.csv. The original successful file is submissions/submission_1.csv. Confirm which submissions are already recorded before taking any upload action.
