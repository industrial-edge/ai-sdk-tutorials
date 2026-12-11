<!--
SPDX-FileCopyrightText: 2025 Siemens AG

SPDX-License-Identifier: MIT
-->

# How to synchronize pipeline inputs for time series

Time series use cases typically involve several signals that you want to sample at a regular rate and feed to your ML model as a time window of multiple samples (for example, 5 samples for 3 variables). These signals are often read from the Industrial Edge Databus, for example captured from PLC tags via the S7 Connector.

The challenge is that data points do not necessarily arrive at a regular rate or synchronously. By default, your Python script is called with a single updated variable while the others are `None`, but the ML model expects a complete matrix of variables over a time window.

| Time stamp | var1 | var2 | var3 |
|---|---|---|---|
| 9:50:28 | None | 230 | None |

From AI SDK and AI Inference Server version 2.10.0, you can configure input synchronization directly in your pipeline. This feature replaces external multi-signal synchronization workarounds.  
You can configure input synchronization directly in the AI Inference Server UI under **Pipeline Settings > Pipeline execution**.

| Time stamp | var1 | var2 | var3 |
|---|---|---|---|
| 9:50:28 | 1.3 | 230 | 5 |

## Configuration options

Input delivery mode can be set to:

- **Independent**
- **Synchronized**

If input synchronization is configured, you can set:

- **Trigger**: **Event** or **Interval**
- **Trigger interval**: editable when **Trigger** is set to **Interval**; be aware that on the AI Inference Server UI you can select the unit of time for synchronization (e.g., seconds), while in AI SDK uses millisecond for this purpose
- **Wait for all initial inputs?**: **Yes** or **No**

If you prefer automation or configuration as code, you can also use AI SDK (`set_input_synchronization()`) to configure the same parameters.

Input synchronization is disabled by default. If you do not configure `inputSync`, pipeline behavior stays unchanged.

!!! note "Compatibility"
    Input synchronization cannot be combined with features such as inter-signal alignment, parallel execution, or batch-input handling.

## Configuring input synchronization

Use `set_input_synchronization()` in your pipeline definition:

```python
from simaticai.deploy.input_synchronization import Trigger

# Event-based synchronization (on any input update)
pipeline.set_input_synchronization(
    trigger=Trigger.Event,
    wait_for_all=True,
)

# Interval-based synchronization (in milliseconds)
pipeline.set_input_synchronization(
    trigger=Trigger.Interval,
    wait_for_all=False,
    interval=1000,
)
```

## Parameters

| Parameter | Default | Values | Description |
| --- | --- | --- | --- |
| `trigger` | - | `Trigger.Event` , `Trigger.Interval` | Defines when synchronized values are injected. |
| `wait_for_all` | `False` | `True`, `False` | If `True`, processing starts after all mapped inputs have at least one value. If `False`, processing starts when the first input arrives and missing inputs are `None`. |
| `interval` | `None` | Positive integer (milliseconds) | Required if `trigger` is interval-based. Ignored for event-based mode. |

## Runtime behavior for interval mode

Choose an interval that is realistically larger than your worst-case inference time. If the pipeline is slower than the configured interval, the system keeps the latest values and drops intermediate ones. This protects runtime stability, but can cause data loss.

In order to avoid data loss, configure an interval that is at least half of the frequency of the fastest expected input. In this case possible duplicate data needs to be handled by an input processing script.

## Compatibility

`set_input_synchronization()` raises a `ValueError` if configuration is invalid, for example when:

- `trigger="interval"` is used without a valid positive `interval`.
- `trigger="event"` is used with `interval` value set.
- Input synchronization is combined with incompatible features such as inter-signal alignment, parallel execution, or batch-input handling.
