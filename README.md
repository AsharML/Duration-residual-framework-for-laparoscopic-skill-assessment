# What video adds beyond time: code and per-recording predictions

Code for: Jamal MA, Najafi B, Nazarahari M. *What video adds beyond time: A
duration-residual framework for automated skill assessment in laparoscopic
training.* Not yet published.

DOI of this record: to be added when release v1.0.0 is archived on Zenodo.

The study predicts the expert global rating score (GRS) of laparoscopic
training recordings from the LASANA (Laparoscopic Skill Analysis and Assessment)
benchmark with a shared X3D-XS video backbone, and measures what video adds once
recording duration is accounted for. The primary tasks are Balloon Resection,
Peg Transfer and Suture & Knot; Circle Cutting is reported separately. CCC is
the concordance correlation coefficient on the test recordings, and brackets
give 95% paired bootstrap intervals.

- **Scoring formulation (full video).** Exemplar-Relative Regression showed no
  consistent advantage over Direct Regression (mean CCC 0.85 and 0.84; pooled
  difference +0.002 [-0.021, 0.020]). Mean Fusion + Consistency was slightly
  higher than Direct Regression (mean CCC 0.87; pooled difference +0.017
  [0.005, 0.032]).
- **Temporal sampling.** Fixed-count clip sampling lowered agreement compared
  with full-video sampling (pooled CCC difference -0.070 for Direct and -0.079
  for Exemplar-Relative).
- **Recording duration.** Adding video to a duration-only linear (OLS) baseline
  raised CCC on Balloon Resection from 0.38 to 0.84 (Direct) and 0.83
  (Exemplar-Relative). Gains were small and uncertain on Peg Transfer (0.78 to
  0.80 and 0.79), and there was no measurable gain on Suture & Knot (0.95 for
  all three).
- **Cost.** 3.35 M parameters, about 98 GFLOPs per three-minute recording, and
  under seven seconds on a CPU for a ten-minute video.

<p align="center">
  <img src="assets/bland_altman.png" width="780" alt="Bland-Altman plots of Direct and Exemplar-Relative Regression on the four LASANA tasks">
  <br>
  <sub>Agreement between predicted and annotated GRS on the test recordings (Bland-Altman, predictions averaged over three seeds): Direct Regression (top) and Exemplar-Relative Regression (bottom), per task.</sub>
</p>

## Quick start

1. **Environment.** Python 3.12, PyTorch 2.10 and CUDA 12.6. In a new Python
   3.12 environment, from the repository folder:

   ```bash
   python -m pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cu126
   python -m pip install --no-deps -e .
   ```

   The main packages are also pinned in `pyproject.toml`, and `environment.yml`
   creates an equivalent conda environment. PyTorch Hub downloads the
   pretrained PyTorchVideo X3D-XS model on first use.
2. **Data.** Download LASANA from <https://doi.org/10.25532/OPARA-1046>. No
   LASANA videos are included here. Point `--lasana-root` at the LASANA folder
   (layout under [Data layout](#data-layout)). Optionally set the `LASANA_ROOT`
   environment variable; the PowerShell run script, the CPU benchmark and the
   dataset tests read it.
3. **Run an experiment** with one of the launchers:

| Experiment | Launcher | Presets / methods | Paper sections |
|---|---|---|---|
| Full-video sampling | `scripts/run_full_video.py` | `mean_fusion` (default), `direct`, `exemplar` | 2.3.1, 2.4–2.5 |
| Fixed-count sampling | `scripts/run_fixed_count.py` (or `scripts/run_fixed_count.ps1`) | `direct` (default), `exemplar` | 2.3.2, 2.6.2 |
| Duration-only baselines (no video) | `scripts/run_duration_only.py` | `--method ols`, `--method spline` | 2.6.1 |
| Duration OLS + visual residual | `scripts/run_duration_residual.py` | `direct` (default), `exemplar` | 2.6.3 |

   Run fixed count before the residual experiment: the residual trainer
   reads the fixed-count frame cache.
4. **Results** are saved per run (see [Where results are saved](#where-results-are-saved));
   collect them into one Excel workbook with `scripts/compile_results.py`.
5. **Interrupted run?** Repeat the same command. The default `--run-mode auto`
   resumes from the last checkpoint (add `--run-mode auto` for the full-video
   `direct` preset, which restarts by default); `--run-mode evaluate` re-scores the best
   checkpoint and `--run-mode restart` trains from scratch.

**Hardware.** Balloon Resection and Suture & Knot were trained on an NVIDIA
GeForce RTX 4090, and Peg Transfer and Circle Cutting on an NVIDIA GeForce RTX
4080-series GPU with 16 GB of memory. A neural run trains for up to 200 epochs
(about one minute per epoch once the frames are cached) and stops after 15
validation checks without improvement. Run one experiment at a time per GPU. A
watchdog restarts the training process if it makes no progress for 10 minutes.

## Reproducing the paper

Run in this order. The commands are in the sections linked below.

| Step | Script | Produces |
|---|---|---|
| 1. Extract frames and sample clips | No separate script: each training script fills its frame cache on first use | Frame caches |
| 2. Fit the [duration-only baselines](#duration-only-baselines) | `scripts/run_duration_only.py` | Duration-only rows of Tables 3 and 5; Table B |
| 3. Train the models (seeds 139, 358 and 605) | [`run_full_video.py`](#full-video), [`run_fixed_count.py`](#fixed-count), then [`run_duration_residual.py`](#duration-ols--visual-residual) | Checkpoints, predictions and metrics of every run |
| 4. Collect the metrics | [`compile_results.py`](#where-results-are-saved) | Tables 3 and 5 |
| 5. Paired bootstrap (seed 20260904, 10,000 resamples) | [`scripts/figures/`](#bootstrap-and-figures) | Table 4 |
| 6. Draw Fig 2 and the Bland-Altman plots | [`scripts/figures/`](#bootstrap-and-figures) | Fig 2; Fig A and Table G |
| 7. Operation counts and CPU timing | [`scripts/supplementary/`, `run_cpu_benchmark.py`](#computational-cost-s1-appendix-sections-3-to-5) | Tables C to F |

Tables B to G and Fig A are in S1 Appendix.

## Results file

`results_per_recording.csv` holds the validation and test predictions behind
the reported results, with one row per recording, model and seed (7,498 rows).

| Column | Contents |
|---|---|
| `task` | `balloon_resection`, `peg_transfer`, `suture_knot` or `circle_cutting` |
| `split` | `validation` or `test` |
| `recording_id` | The LASANA file name, unchanged |
| `model` | One code from the next table |
| `seed` | 139, 358 or 605; `NA` for the two duration-only models |
| `duration_s` | Left-camera recording length in seconds, as recorded for that model |
| `annotated_grs` | Released LASANA score |
| `predicted_grs` | Prediction on the released GRS scale. For the residual models, the final value after adding the OLS prediction. |

| Model code | Model in the paper | Rows |
|---|---|---:|
| `full_direct` | Full-video Direct Regression | 978 |
| `full_exemplar` | Full-video Exemplar-Relative Regression | 978 |
| `full_fusion` | Mean Fusion + Consistency | 978 |
| `fixed_direct` | Fixed-count Direct Regression | 978 |
| `fixed_exemplar` | Fixed-count Exemplar-Relative Regression | 978 |
| `residual_direct` | Duration-plus-video residual, direct | 978 |
| `residual_exemplar` | Duration-plus-video residual, exemplar-relative | 978 |
| `duration_ols` | Duration-only OLS | 326 |
| `duration_spline` | Duration-only spline | 326 |

The `duration_ols` rows use the OLS fit made inside the residual runs, so they
match the baseline that the residual models correct. `duration_s` can differ
slightly between models for the same recording. The difference is above one
second for 3 of the 326 recordings and at most 12.05 seconds. Pandas reads the
`NA` seeds as missing values.

## Data layout

```
LASANA_ROOT/
  Annotation/<task>.csv          official GRS annotations
  Annotation/<task>_split.csv    official train/val/test split
  <task>/left/                   left-camera videos
```

Task folder names are `BalloonResection`, `PegTransfer`, `SutureAndKnot` and
`CircleCutting`. Frame caches are created under the LASANA root on first use
(`FrameGridCache` for full video, `FrameGridCache_FixedCountResampled` for
fixed count and residual); `--frame-cache-root` puts them elsewhere.

## Repository layout

| Path | Contents |
|---|---|
| `src/lasana_osat/trainer.py` | The single training loop used by every neural experiment: references, optimization, validation, checkpoint selection, final evaluation, hang watchdog |
| `src/lasana_osat/experiments/full_video.py` | Full-video sampling (Section 2.3.1) |
| `src/lasana_osat/experiments/fixed_count.py` | Fixed-count sampling (Section 2.3.2) |
| `src/lasana_osat/experiments/duration_residual.py` | Duration OLS + visual residual (Section 2.6.3) |
| `src/lasana_osat/duration_baselines.py` | Duration-only OLS and spline baselines, no video (Section 2.6.1) |
| `src/lasana_osat/models.py` | X3D-XS model, projection, attention pooling, cross-attention, reference gate, loss |
| `src/lasana_osat/engine.py` | Per-recording training/inference steps and the reference bank |
| `src/lasana_osat/core.py` | LASANA discovery, frame caching, augmentation, loaders, metrics |
| `src/lasana_osat/results.py` | Collects finished runs into one table / workbook |
| `src/lasana_osat/cpu_benchmark.py` | CPU inference timing, memory and GFLOPs of trained models (S1 Appendix, Section 5) |
| `scripts/` | Launchers, `run_fixed_count.ps1`, `run_cpu_benchmark.py`, `compile_results.py`; `scripts/figures/` holds the figure scripts, `scripts/supplementary/` the fvcore operation counts (S1 Appendix, Tables C and D) |
| `tests/` | Fast checks of the paper's rules (see [Tests](#tests)) |

## Shared model and training

All neural experiments share the same model and training loop; each
experiment class supplies only what differs (frame cache, clip sampling,
regression target, outputs).

| Setting | Configuration |
|---|---|
| Backbone | Pretrained X3D-XS with the classifier, head activation and head dropout removed. Stem and stages 1–3 frozen, stage 4 and the X3D head fine-tuned, batch-normalization statistics frozen. Input: four-frame clips at 2.5 Hz, 182 × 182 crop from a 224 × 224 JPEG cache. |
| Augmentation (training) | Horizontal reflection, affine transform, brightness scaling and random crop, applied consistently within a clip. Evaluation uses a centre crop. |
| Head | 2,048 → 128 projection with positional encoding. Direct branch: attentive pooling and a score MLP. Exemplar branch: four-head cross-attention to each of three references (the highest-scoring training recordings, excluded from target training), a relative score head, and a learned gate over the reference-anchored predictions. |
| Loss | Huber (`delta=0.5`) on GRS standardized with the training split; Mean Fusion adds the consistency penalty. Predictions are returned to the released GRS scale for evaluation. |
| Optimizer | Adam, backbone learning rate `1e-5`, head `1e-4`, no weight decay, gradient-norm clipping at 1.0. One recording per step; clip micro-batches of 256 with gradients and 40 without. |
| Checkpoint selection | Validation every 2 epochs, up to 200 epochs, patience 15 checks. The first finite validation CCC initializes the tracked value; later checks use `tracked = s * tracked + (1 - s) * current`, and a checkpoint is saved on a strict increase. `s` is the `CCC_SMOOTHING` constant at the top of each launcher: 0.5 for full video and fixed count, 0.0 (unsmoothed) for the residual runs. |

Training references are re-encoded with augmentation (without gradients) at
the start of every epoch; validation and test use unaugmented reference
features. Training-split metrics are logged but never used for selection.
Each launcher prints the loaded trainer path and version, and every run
records the trainer version and git commit in `config_and_metrics.json`.

## Full video

[scripts/run_full_video.py](scripts/run_full_video.py). Clip count grows with
recording length. Training targets draw one random start per temporal stratum
each epoch; references, validation and test use deterministic midpoint starts.

| Preset | Formulation | Score | Consistency weight |
|---|---|---|---|
| `mean_fusion` | Mean Fusion + Consistency | Arithmetic mean of the Direct and Exemplar predictions | 0.10 |
| `direct` | Direct Regression | Direct branch only | 0 |
| `exemplar` | Exemplar-Relative Regression | Gated average of predictions relative to three training references | 0 |

```bash
python scripts/run_full_video.py --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/full_video/mean_fusion" --tasks BalloonResection --seeds 139
python scripts/run_full_video.py --preset direct --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/full_video/direct" --tasks BalloonResection --seeds 139
python scripts/run_full_video.py --preset exemplar --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/full_video/exemplar" --tasks BalloonResection --seeds 139
```

| Argument | Default |
|---|---|
| `--tasks` | All four tasks. The paper reports Circle Cutting separately from the primary-task average. |
| `--seeds` | 139, 358 and 605 |
| `--frame-cache-root` | `FrameGridCache` under the LASANA root (shared by all presets) |
| `--run-mode` | `restart` for `direct`, `auto` for the others |

Full video writes its run directories directly under `--output-root`, so give
each preset its own output root as above.

## Fixed count

[scripts/run_fixed_count.py](scripts/run_fixed_count.py). Every recording in a
task contributes K clips, where K is the training-split median
2.5-Hz-equivalent frame count divided by four and rounded up (computed before
the references are set aside):

| Task | K | Cached frames per recording (4K) |
|---|---:|---:|
| Balloon Resection | 128 | 512 |
| Peg Transfer | 86 | 344 |
| Suture & Knot | 145 | 580 |
| Circle Cutting | 116 | 464 |

Each recording is resampled to 4K uniformly spaced native frames (both
endpoints included). The 4K − 3 valid four-frame clip starts are split into K
strata with one start per stratum: random each epoch for training targets, the
earlier midpoint for references, validation and test. Direct and Exemplar are
trained separately, without fusion or consistency regularization, and
duration is never a model input.

```bash
python scripts/run_fixed_count.py --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/fixed_count" --tasks BalloonResection --seeds 139
python scripts/run_fixed_count.py --preset exemplar --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/fixed_count" --tasks BalloonResection --seeds 139
```

Results go under `<output-root>/direct/` or `<output-root>/exemplar/`.
Omitting `--tasks` and `--seeds` runs all four tasks at seeds 139, 358 and 605.

On Windows, [scripts/run_fixed_count.ps1](scripts/run_fixed_count.ps1) runs
Direct then Exemplar and logs each to `log_<preset>.txt` in the output root.
With no selection it runs Peg Transfer at all three seeds:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run_fixed_count.ps1 -LasanaRoot "LASANA_ROOT"
powershell -ExecutionPolicy Bypass -File scripts\run_fixed_count.ps1 -LasanaRoot "LASANA_ROOT" -Tasks BalloonResection,PegTransfer,SutureAndKnot -Seeds 139
```

`-LasanaRoot` defaults to `$env:LASANA_ROOT` and `-Python` to
`$env:LASANA_PYTHON` or `python`; `-Presets`, `-OutputRoot` (default
`<LASANA root>/FixedCount_UnifiedTrainer`) and `-CacheRoot` are optional.

## Duration-only baselines

[scripts/run_duration_only.py](scripts/run_duration_only.py). The only input is
the recording duration in seconds (left-camera frame count divided by reported
frame rate); no frame cache or GPU is needed. Each task's model is fitted on
the official training split (all training recordings) and evaluated on train,
validation and test. The fits are deterministic, so there are no seeds.

| Method | Model |
|---|---|
| `ols` | `GRS = intercept + slope × duration` (scikit-learn `LinearRegression`); the primary baseline and the model the residual experiment builds on |
| `spline` | Nonlinear sensitivity analysis: cubic spline (3 or 4 knots at training-duration quantiles, linear extrapolation) + ridge (alpha 0.1, 1 or 10). The six candidates are fitted on train; the one with the highest validation CCC is frozen and tested. All four tasks select alpha 0.1, with 3 knots for Balloon Resection and Peg Transfer and 4 for Suture & Knot and Circle Cutting. |

```bash
python scripts/run_duration_only.py --method ols --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/duration_only"
python scripts/run_duration_only.py --method spline --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/duration_only"
```

`--tasks` limits the run to some tasks (default: all four).

## Duration OLS + visual residual

[scripts/run_duration_residual.py](scripts/run_duration_residual.py). For each
task the trainer fits OLS of released GRS on duration using all training
recordings, standardizes the training residuals, and trains a fixed-count
Direct or Exemplar model to predict them (exemplar references are anchored by
their standardized residuals). At evaluation the predicted residual is
returned to GRS units and added to the OLS prediction; checkpoints are
selected on unsmoothed validation CCC of that reconstructed GRS.

```bash
python scripts/run_duration_residual.py --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/residual" --tasks BalloonResection --seeds 139
python scripts/run_duration_residual.py --preset exemplar --lasana-root "LASANA_ROOT" --output-root "RESULTS_ROOT/residual" --tasks BalloonResection --seeds 139
```

The residual trainer reads the fixed-count cache (`--frame-cache-root`,
default `FrameGridCache_FixedCountResampled` under the LASANA root), including
each recording's duration from its `metadata.json`. Results go under
`<output-root>/direct/` or `<output-root>/exemplar/`.

## Where results are saved

Each neural run gets its own directory named after the experiment, task,
formulation and seed, e.g.
`RESULTS_ROOT/fixed_count/direct/FixedCount_PegTransfer_absolute_only_K86_seed139/`:

| File | Contents |
|---|---|
| `config_and_metrics.json` | Final **val and test CCC, Spearman ρ, Pearson, MAE** (`metrics.val`, `metrics.test`), selected epoch, full configuration, references, sampling, trainer version and git commit |
| `predictions_val.csv`, `predictions_test.csv` | Per-recording target and prediction on the released GRS scale |
| `training_history.csv` | Per-epoch train loss/CCC and, every second epoch, validation CCC and the smoothed (tracked) value |
| `best_model.pth`, `last_checkpoint.pth` | Selected checkpoint and the resume point |

Duration-only fits write `<output-root>/<method>/<task>/metrics.json` (fitted
coefficients, metrics and, for the spline, every validation candidate) and
`predictions.csv`, plus `<output-root>/<method>/summary.csv`.

To gather everything into one workbook, pass any number of results roots;
they are searched recursively:

```bash
python scripts/compile_results.py "RESULTS_ROOT/fixed_count" "RESULTS_ROOT/duration_only" --out compiled_results.xlsx
```

The workbook has three sheets: **Test CCC** (method × task grid of mean test
CCC), **Summary** (mean and standard deviation over seeds of val/test CCC, ρ,
Pearson and MAE per method and task) and **Runs** (one row per run with its
directory). The grid is also printed to the console.

## Bootstrap and figures

The two scripts in `scripts/figures/` read finished runs, all kept under one
results folder. The first lists the prediction files it finds in a catalogue,
and the second reads that catalogue:

```bash
python scripts/figures/discover_figure_inputs.py --results-root "RESULTS_ROOT" --output-dir "FIGURE_INPUTS"
python scripts/figures/plot_figures_2_3.py --catalogue-csv "FIGURE_INPUTS/lasana_figure_input_catalogue.csv" --output-dir "PAPER_FIGURES"
```

Between the two commands, edit `lasana_figure_input_catalogue.csv`:

1. In `input_role`, rename `absolute_fixed_count` to `absolute_control` and
   `exemplar_fixed_count` to `exemplar_control`.
2. Copy the 12 `fusion_consistency_full` rows (four tasks, three seeds) from
   `lasana_discovery_candidates.csv`, matching the column names.
3. In the four `duration_only_external` rows, set `predictions_file` to
   `RESULTS_ROOT/duration_only/ols/<task>/predictions.csv`.

For the residual versus spline comparison in Table 4, point the rows of edit 3
to `duration_only/spline/` instead and run the second script again with a
different `--output-dir`. Take Fig 2 from the OLS run.

The output names use earlier figure numbers:

| Output | In the paper |
|---|---|
| `Figure2_paired_bootstrap.xlsx` | Table 4, part A |
| `DurationControl_paired_bootstrap.xlsx` | Table 4, parts B, C and D (OLS or spline, depending on edit 3) |
| `Figure3_Duration_Residual_Comparison` | Fig 2 |
| `Figure4_BlandAltman`, `Figure4_agreement_summary.csv` | S1 Appendix, Fig A and Table G |
| `Figure2_Absolute_vs_Exemplar_Error_Distributions` | Not used in the paper |

## Computational cost (S1 Appendix, Sections 3 to 5)

All three read trained full-video Mean Fusion checkpoints (`best_model.pth`);
run folders are found by the current name (`FullVideo_{task}_fused_seed{seed}`)
or the earlier `ExAQA_..._PREDfused_FUSEmean_seed{seed}` name.

**CPU inference benchmark (Section 5, Tables E and F).** Times direct-from-video inference (decoding,
clip assembly, X3D-XS, head) on the CPU with the GPU hidden, records peak
memory, and counts GFLOPs. Run the short settings sweep once per machine, then
the benchmark:

```bash
python scripts/run_cpu_benchmark.py --mode sweep --results-root RESULTS_ROOT --seeds 358
python scripts/run_cpu_benchmark.py --mode benchmark --results-root RESULTS_ROOT --seeds 358
```

Defaults: all four tasks, threads 1, 8 and 32, five timed trials per recording
(median reported), and three training recordings per task (shortest, median,
longest). Each run folder gets `cpu_inference_benchmark/`; the combined
`cpu_inference_benchmark.xlsx`, `cpu_inference_by_length.xlsx` and
`S5_cpu_inference.xlsx` (with a Markdown draft of the Section 5 text) go to
`RESULTS_ROOT`. `--mode workbook` rebuilds these from saved results. For stable
timings, plug the machine in, use a high-performance power plan and close other
heavy programs.

**Operation counts (Sections 3 and 4).** fvcore, one multiply-accumulate = one
operation. `table_s3_fvcore.py` counts the present model at each task's clip
budget K (Table C); `table_s4_fvcore.py` compares it with released skill-assessment models, cloned at fixed commits into
`external_repos/` (needs git, internet once, and `pip install -e .[compare]`):

```bash
python scripts/supplementary/table_s3_fvcore.py --results-root RESULTS_ROOT --seed 358
python scripts/supplementary/table_s4_fvcore.py --checkpoint RESULTS_ROOT/<Peg Transfer run>/best_model.pth
```

Both write an `.xlsx` and `.csv` in the current folder (`--output` to change).
If the CPU benchmark has run, pass its `reference_bank_cpu.pt` to
`table_s4_fvcore.py` with `--reference-bank` (`table_s3_fvcore.py` finds it itself) to use the real reference lengths.

## Tests

`tests/` holds fast checks of the rules the paper states, so an edit that
changes them fails in seconds rather than after a long training run:

| File | Checks |
|---|---|
| `test_selection_and_metrics.py` | Smoothed-CCC checkpoint selection (initialization, 0.5 and 0 smoothing, a sequence from a real log); CCC, MAE and Pearson on known inputs |
| `test_fixed_count_sampling.py` | One clip start per stratum, earlier-midpoint starts for evaluation and references, per-epoch random starts for training, too-short recordings rejected, 2.5-Hz grid frame count, K = ceil(median / 4) |
| `test_duration_baselines.py` | OLS on an exact line; spline fitted on train and selected on validation, with tie-breaking; with the dataset, that OLS and spline reproduce the expected test CCCs |
| `test_results.py` | Result collection, seed averaging and the workbook |

```bash
python -m pytest
```

Tests marked `lasana` need the dataset: set `LASANA_ROOT` to run them;
otherwise they are skipped. The suite takes about 10 seconds and needs no GPU.

## Licence

- **Code:** MIT License, see [LICENSE](LICENSE).
- **`results_per_recording.csv`:** Creative Commons Attribution 4.0
  International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
  The recording names and annotated scores in it come from the
  [LASANA dataset](https://doi.org/10.25532/OPARA-1046) by Funke et al., also
  released under CC BY 4.0.
- **Third-party code:** `scripts/supplementary/table_s4_fvcore.py` rebuilds one
  model with arguments copied from
  [SlowFast](https://github.com/facebookresearch/SlowFast)
  (`slowfast/models/ptv_model_builder.py`, Apache License 2.0). The other
  compared models are downloaded from their own repositories when the script
  runs and are not included here.
