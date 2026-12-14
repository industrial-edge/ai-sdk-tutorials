<!--
SPDX-FileCopyrightText: 2025 Siemens AG

SPDX-License-Identifier: MIT
-->

# Howto notebooks

This collection of Jupyter notebooks provides runnable examples of various steps in the ML workflow to help you master pipeline creation.

## Currently available

### Model conversion  

As the GPURuntime step of `AI Inference Server GPU accelerated` supports only ONNX models, we need to convert our model if it is created using another framework. In case your model is created using another framework, please find the most recent and appropriate converter on official [https://onnx.ai](https://onnx.ai/supported-tools.html#buildModel) pages.

- Our examples:
  - Keras to ONNX
  - PyTorch to ONNX
  