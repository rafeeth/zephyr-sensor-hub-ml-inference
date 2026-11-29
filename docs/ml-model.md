# Model A: Anomaly Detection with Edge Impulse

Back to [overview](../README.md) · Next: [Porting to Zephyr](zephyr-port.md)

This document covers how the model was built. The model is **complete**; further models are planned.

## 1. Model summary

| Item | Detail |
|---|---|
| Platform | Edge Impulse |
| Goal | Detect abnormal electrical behaviour from the ADC's instantaneous measurements |
| Learning type | Unsupervised **anomaly detection** (K-means). No labelled classes (`EI_CLASSIFIER_LABEL_COUNT = 0`) |
| Input | One sample of **38 float features** (`EI_CLASSIFIER_NN_INPUT_FRAME_SIZE = 38`), the set of system parameters the measurement IC produces every 500 ms |
| Output | A single **anomaly score** (higher = further from the learned "normal" clusters) |
| Engine | Edge Impulse SDK, interpreter-free (`EI_CLASSIFIER_INFERENCING_ENGINE = EI_CLASSIFIER_NONE`): K-means is plain C++ maths, no TFLite needed |

## 2. Workflow

1. **Collect data** from the running device in normal operating conditions (system-parameter vectors from the measurement IC).
2. **Create an impulse** with a raw-data input block (window = 1 sample, no time-series windowing) and an anomaly-detection (K-means) learning block.
3. **Train** and inspect the anomaly score on normal vs. abnormal test data, then pick thresholds (see below).
4. **Deploy** as a *Zephyr library* from Edge Impulse Studio. This produces `model-parameters/` and `tflite-model/` sources.
5. **Port** the generated code into the firmware using the *Edge Impulse Zephyr SDK*. See [Porting to Zephyr](zephyr-port.md).

## 3. Turning a score into a status

The score is mapped to three states in [inference.h](../../src/inference/inference.h):

| Score | State |
|---|---|
| `<= 150` | `Normal` |
| `> 150` (`WARNING_SCORE_THRESHOLD`) | `Warning` |
| `> 300` (`CRITICAL_SCORE_THRESHOLD`) | `Critical` |

These thresholds were chosen from observed scores on normal data and should be re-tuned for each model and dataset.
