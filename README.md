<!--
SPDX-FileCopyrightText: 2025 Siemens AG

SPDX-License-Identifier: MIT
-->

# AI SDK, Tutorials and guides

## Introduction to AI SDK

The AI Software Development Kit, or AI SDK for short, is a set of Python libraries. These libraries provide building blocks for automating the creation, packaging, and testing of inference pipelines for the AI Inference Server.

You can consider AI SDK to be the entry point into Siemens' Industrial AI portfolio.
AI SDK helps you in a number of steps in a machine learning workflow, like packaging models and their dependencies, verifying and testing the package locally, and creating the inference pipeline package to run your model on AI Inference Server.

- AI SDK versions 2.4.0 and later are available on [pypi.org](https://pypi.org/project/simaticai/) under the name _simaticai_.
- Previous versions can be downloaded from [pypi.org](https://pypi.org/project/simaticai/#history).

## Tutorials and guides

This collection of guidelines, howto examples, and use case specific solutions contains all the information and dependencies needed for a quick and smooth start of using AI SDK.

We recommend studying the [End-to-end tutorials](./e2e-tutorials/README.md) first.\
The tutorials will guide you through a notebook-based ML workflow starting with training an example model and show you the recommended way to use the AI SDK for packaging a trained model for deployment and to test such packages.\
The End-to-End tutorials cover the following machine learning workflow steps:

- Training data preparation
- Training models
- Packaging models as an inference pipeline
- Testing of packaged inference pipelines
- Generating the inference pipeline for AI@Edge

You can also use these tutorials as a starting point for packaging and testing your own models.

> **Hint**\
> Starting with version 2.6.0, we test the tutorials only on Python 3.12 for Linux type OS.
> All of represented examples can be tried in other environments, but the best experience is guaranteed only in the environment described above.
>
>
> **Hint**\
> If you want to run these end-to-end tutorials, you need to set up your environment with appropriate dependencies. Each tutorial explains how to set up the environment in its README.md file

Our [Howto guides](./howto-guides/README.md) provide tips and tricks on specific aspects of packaging your ML model for running on AI Inference Server.

And lastly, the [Howto notebooks](./howto-notebooks/README.MD) provide runnable examples of various steps in the ML workflow to help you master pipeline creation.
