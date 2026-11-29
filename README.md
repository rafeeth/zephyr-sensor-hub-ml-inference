# Running ML Inference on a Microcontroller with Zephyr

Lessons from adding on-device **anomaly detection** (Edge Impulse, K-means) to an existing Zephyr RTOS multi-sensor hub running on a Renesas **EK-RA6M5** (Cortex-M33).

The base application samples a multi-channel energy-measurement IC over SPI, reads an RTC over I2C, drives an LCD and serves a UART protocol, using threads and **zbus** for messaging. On top of that, the controller now classifies its own measurements in real time, with no cloud and no host PC.

> Status: **Model A (anomaly detection on electrical system parameters) is complete.** Further models are planned.

## What is covered

| Doc | Content |
|---|---|
| [Model A](docs/ml-model.md) | The ML project: goal, inputs and outputs, Edge Impulse workflow, score thresholds |
| [Porting to Zephyr](docs/zephyr-port.md) | Adding the SDK as a module, wrapping the model, C++ config, the inference thread, build |
| [Lessons learned](docs/lessons-learned.md) | What worked, what to watch for, next steps |

## How it fits together

1. **Train** the anomaly model in Edge Impulse on normal device data.
2. **Export** it as a Zephyr C++ library and drop it into an out-of-tree module.
3. **Run** it in a dedicated thread that reads the latest sensor data from a zbus channel, scores it, and publishes a `Normal` / `Warning` / `Critical` result on another zbus channel.

The inference thread follows the same start-up gate and zbus pattern as the rest of the firmware, so the ADC code does not change.

## Quick start

See [Build](docs/zephyr-port.md#5-build) for the commands and prerequisites.

