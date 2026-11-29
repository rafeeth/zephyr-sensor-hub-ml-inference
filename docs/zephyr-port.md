# Porting the Model into the Zephyr Project

Back to [overview](../README.md) · Previous: [Model A](ml-model.md) · Next: [Lessons learned](lessons-learned.md)

This document shows how the exported Edge Impulse model was added to an existing Zephyr RTOS application (Renesas EK-RA6M5, Cortex-M33).

## 1. Add the Edge Impulse SDK as a Zephyr module

In [west.yml](../../west.yml):

```yaml
- name: edge-impulse-sdk-zephyr
  path: modules/edge-impulse-sdk-zephyr
  west-commands: west/west-commands.yml
  revision: v1.94.2
  url: https://github.com/edgeimpulse/edge-impulse-sdk-zephyr
- name: tflite-micro
  path: modules/tflite-micro
  ...
```

Then run `west update`. `tflite-micro` is required by the SDK module even though this particular model does not use TFLite.

## 2. Wrap the generated model as an out-of-tree module

The Edge Impulse export is dropped into [modules/model1_anomaly_detection/](../../modules/model1_anomaly_detection) with a minimal `zephyr/module.yml` and `CMakeLists.txt`:

```yaml
# zephyr/module.yml
name: inference v2
build:
  cmake: .
  depends:
    - edge-impulse-sdk-zephyr
```

```cmake
# CMakeLists.txt
RECURSIVE_FIND_FILE_APPEND(MODEL_SOURCE "tflite-model" "*.cpp")
zephyr_include_directories(.)
zephyr_library_sources(${MODEL_SOURCE})
```

It is registered in the application [CMakeLists.txt](../../CMakeLists.txt) via `ZEPHYR_EXTRA_MODULES`, the same way as the sensor drivers. Keeping each model in its own module makes it easy to swap or add models (model B, C, ...) without touching application code.

## 3. Enable C++ and the SDK in `prj.conf`

The application was pure C; the Edge Impulse API is C++, so:

```
CONFIG_CPP=y
CONFIG_GLIBCXX_LIBCPP=y
CONFIG_NEWLIB_LIBC=y
CONFIG_NEWLIB_LIBC_FLOAT_PRINTF=y
CONFIG_FPU=y
CONFIG_HEAP_MEM_POOL_SIZE=10240
CONFIG_EDGE_IMPULSE_SDK=y
```

And in the application [CMakeLists.txt](../../CMakeLists.txt) the glob picks up the new C++ source:

```cmake
"${CMAKE_CURRENT_SOURCE_DIR}/src/inference/*.cpp"
```

## 4. Application glue: inference.cpp

A dedicated thread does the inference, following the same pattern as every other thread in the app. The source is [src/inference/inference.cpp](../../src/inference/inference.cpp).

```
 ADC thread --publish--> zbus_sensor_data --notify--> inference_thread
                                                          |
                                         copy 38 params into float features[]
                                                          |
                                         run_classifier()  (Edge Impulse)
                                                          |
                              score -> Normal / Warning / Critical
                                                          |
                                         publish --> zbus_inference_result
```

Key points:

- **Start-up gate.** `inference_thread` blocks on `k_event_wait(&system_ready, EVENT_INFERENCE, ...)`; `platform.c` posts `EVENT_INFERENCE` once the inference engine is initialised.
- **zbus subscriber.** `initialize_inferencing()` attaches the thread's subscriber to `zbus_sensor_data` at run time (`zbus_chan_add_obs`). No coupling to the ADC code: the ADC thread simply publishes as before.
- **Feature buffer.** `adc_system_params[]` (int32) are cast to `float` into a static `features[TotalSystemParams]` array. The count must equal the model's input size (38).
- **Signal callback.** Edge Impulse reads features through a `signal_t` whose `get_data(offset, length, out)` callback `memcpy`s from the buffer.
- **Result channel.** `InferenceResult { anomaly_score, anomaly_type }` is published on `zbus_inference_result`, where the display, serial protocol or any future consumer can subscribe.
- **Static allocation.** Thread via `K_THREAD_DEFINE`, buffers static, consistent with the rest of the firmware.

## 5. Build

```
west init --local <this-repo>
west update
west build -b ek_ra6m5 <this-repo> -- -DDTC_OVERLAY_FILE=boards/custom_board.overlay
```

Prerequisites (Zephyr SDK 0.17.2, Python requirements) are in [docs_1/setup.md](../../docs_1/setup.md).
