# Lessons Learned

Back to [overview](../README.md) · Previous: [Porting to Zephyr](zephyr-port.md)

## What worked and what to watch for

1. **Pick the model type to fit the MCU.** K-means anomaly detection needs no neural-network runtime, so flash/RAM cost is small and latency is trivial at a 500 ms sample period. Reach for TFLite Micro only when needed.
2. **Treat the model as a module.** An out-of-tree Zephyr module plus `ZEPHYR_EXTRA_MODULES` keeps generated code isolated and replaceable.
3. **Feature order and scaling must match training exactly.** The runtime vector must have the same 38 parameters, in the same order and units, as the training data. A mismatch silently gives meaningless scores.
4. **Unit consistency matters more than model quality.** Integer ADC values cast to float must be in the same scale as the data the model was trained on.
5. **C++ in a C project is cheap but not free.** Enable `CONFIG_CPP`, a libc with float support and the FPU; mind the heap size (`CONFIG_HEAP_MEM_POOL_SIZE`) and the thread stack. The inference thread stack is currently 1 KB, so check it with the thread analyzer when adding models.
6. **Decouple via messaging.** zbus lets inference be added without changing the sensor code, and its output can be consumed anywhere.
7. **Thresholds are part of the product.** Scores are relative to the training set; keep thresholds configurable and re-tune them per model.
8. **Gate on readiness.** The `k_event` start-up gate avoids running inference before the sensors deliver valid data.

## Next steps

- Models B and beyond, each in its own module with its own inference thread and result channel.
- Report flash/RAM footprint and inference time measurements.
- Show the anomaly state on the LCD and over the UART protocol.
