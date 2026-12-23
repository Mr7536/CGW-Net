# CGW-Net

> The source code will be made publicly available in this repository upon acceptance of the paper.

**CGW-Net: A Center-Guided Robust Watermarking Network for Vector Maps via Multi-Frequency Angular Mapping**

**CGW-Net** is a PyTorch framework for robust watermarking of vector maps. It detects whether an edited map carries the target watermark without requiring the original map or recovering the message bit by bit.

## Overview

- **Encoder (`E-net`)** combines local coordinates and turning angles with a 48-bit watermark to predict small, bounded shifts in vertex coordinates.
- **Decoder (`D-net`)** uses a Transformer to capture relationships between consecutive edges and produces a 48-dimensional feature vector for each map object.

## Overall Architecture

[![Overall architecture of CGW-Net](./image/image.png)](./image/image.png)

The four branches share a single decoder. During training, it sees the original object and its watermarked copy both before and after the same edit. This helps the decoder distinguish the watermark from editing artifacts.

## Main Features

- **Multi-frequency angular mapping** makes subtle changes in local turning angles easier to detect.
- **Paired augmentation** simulates vertex deletion, vertex insertion, coordinate noise, and noise on newly inserted vertices.
- **Center-guided detection** uses the mean distance from object features to a fixed center. A map is classified as watermarked when this distance is at or below a calibrated threshold.

## Repository Structure

```text
vectormap/
├── models/                 # Transformer-based encoder and decoder
├── encoder_geometry.py     # Local coordinates and angular features for E-net
├── geometric_features.py   # Angular mapping configuration for D-net
├── vector_data.py          # GeoJSON loading and geometry processing
├── vector_augmentation.py  # Paired training augmentations
├── vector_attacks.py       # Single and combined attacks for evaluation
├── vector_loss.py          # Watermark detection and coordinate fidelity losses
├── threshold_utils.py      # Threshold selection and calibration data checks
├── train.py                # Four-branch training
├── 2-Branch.py             # Two-branch ablation
├── 3-Branch.py             # Three-branch ablation
├── scale2.py               # Threshold calibration and watermark detection
└── test.py                 # Robustness and embedding distortion evaluation
```

## Environment

The examples use Python 3.11, PyTorch, NumPy, and tqdm. A CUDA-capable GPU is recommended for training. Once the code is released, run the commands below from `vectormap/` in the same Bash session.

```bash
python -m pip install torch numpy tqdm
```

## Dataset Layout

Prepare unwatermarked GeoJSON maps in separate training, validation, and test splits. Each `.geojson` or `.json` file represents one map. The loader supports 2D lines and polygons, including multipart geometries and polygon holes.

```text
../datasets_for_vectormap/IRSAMap_V2/
├── train/label_geojson_clean_all_buckets/
├── val/label_geojson_clean_all_buckets/
└── test/label_geojson_clean_all_buckets/
```

The paper uses IRSAMap for training and evaluates cross-dataset generalization on Map2ImLas and SpaceNet8. For a custom dataset, point `DATA` to its root directory and set `LAYER` to the map folder within each split.

## Training

The following command trains the four-branch model from scratch. The encoder and decoder are jointly optimized with AdamW. The loss encourages watermarked features to approach the fixed center and unwatermarked features to move away, while penalizing vertex displacement.

```bash
DATA=../datasets_for_vectormap/IRSAMap_V2
LAYER=label_geojson_clean_all_buckets
RUN="runs/$(date +%Y%m%d_%H%M%S)"

python train.py \
  --vector-data-root "$DATA" --vector-label-dir "$LAYER" \
  --batch-size 10 --epoch 100 --device cuda \
  --output-path "$RUN/train"
```

Each run creates a timestamped folder under `$RUN/train` with `train_log.txt`, `val_log.txt`, and `coating_best.pth`. The checkpoint with the lowest validation loss includes the model weights, watermark message, and feature center. Training does not resume automatically.

`--batch-size` sets the maximum number of map files per batch. To try the pipeline on a small subset, use `--batch-size 1 --epoch 1 --device cpu`. For ablation studies, replace `train.py` with `2-Branch.py` or `3-Branch.py` and start a new run.

## Inference and Evaluation

### 1. Calibrate the detection threshold

Use the validation maps to select a threshold that minimizes the average of the false positive and false negative rates. Recalibrate whenever you change checkpoints. Keep the test maps separate from the calibration data.

```bash
CKPT=$(find "$RUN/train" -name coating_best.pth -print -quit)
THRESHOLD="$RUN/calibration/threshold.json"

python scale2.py analyze \
  --checkpoint "$CKPT" --calibration-dir "$DATA/val/$LAYER" \
  --output-dir "$RUN/calibration"
```

### 2. Detect watermarks in existing maps

Set `--input-dir` to a single map or a directory. This command checks the supplied maps without embedding a new watermark.

```bash
python scale2.py detect \
  --checkpoint "$CKPT" --threshold-file "$THRESHOLD" \
  --input-dir "$DATA/test/$LAYER" --output-dir "$RUN/detect"
```

### 3. Evaluate robustness

`test.py` embeds a watermark in each test map and applies the same attack to the original and watermarked versions. The example below randomly removes 30% of the objects, then adds noise to a subset of the remaining vertices.

```bash
python test.py \
  --checkpoint "$CKPT" --threshold-file "$THRESHOLD" \
  --test-dir "$DATA/test/$LAYER" --output-dir "$RUN/crop_noise" \
  --attack crop+noise --crop-ratio 0.3 --noise-ratio 0.1 --noise-strength 0.005
```

For a baseline, use `--attack none` and a fresh output directory. Other options include `translate`, `rotate`, `scale`, `insert`, and `delete`. The `delete` attack removes vertices, while `crop` removes whole objects. Combine attacks with `+` in execution order.

## Metrics and Outputs

| Output | Contents |
| --- | --- |
| `calibration/threshold.json` | Selected threshold and the associated checkpoint information |
| `detect/file_predictions.csv` | Mean center distance and predicted label for each input map |
| `detect/detection_summary.json` | Counts of watermarked, unwatermarked, and unevaluated maps |
| `crop_noise/test_summary.json` | True positive rate, false positive rate, accuracy, ROC AUC, and coordinate errors |
| `crop_noise/test_predictions.csv` | Predictions for each original and watermarked map |
| `crop_noise/test_distances.csv` | Per-map distances, coordinate RMSE, MAE, and vertex displacements |

All paths are relative to `$RUN`. Coordinate errors are measured before attacks in the original map units. By default, evaluation saves metrics and predictions without writing watermarked map files.
