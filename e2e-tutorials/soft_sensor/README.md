<!-- SPDX-FileCopyrightText: Siemens AG 2021. -->
<!-- SPDX-License-Identifier: MIT -->

# AI SDK Soft Sensor e2e tutorial

This is a machine learning project intended to create a pipeline with a Soft Sensor running on AI Inference Server.  
The project example is designed to be extracted into a folder and the example notebooks executed in an interactive Python notebook editor such as Jupyter lab or Visual Studio Code.

## Use case

The diagram below shows a workflow for producing a liquid mixture, which has two components, `liquid A` and `liquid B`, with given temperatures and dosing rates, `temperature A/B` and `valve position A/B`.  
These affect the final property of the mixture, which we assume is the `pH value` of the liquid C.

We can measure the temperatures and velocities, but cannot measure the pH value directly.

Our real, physical sensors provide data over PROFINET IO, with 60 data points per minute for each tag.

We are building a Linear Regression model to predict the final pH value of the mixture C, and then calculate the required changes of velocity A and B.

![workflow](./documents/workflow.png)

## How to create the Pipeline

The example demonstrates the four stages of deploying a model to AI Inference Server, such as

- Creating and training a regression model
  - Notebook [10-CreateRegressionModel](./notebooks/10-CreateRegressionModel.ipynb)
- Implementing inference wrapper for the model
  - Notebook [20-CreateInferenceWrapper](./notebooks/20-CreateInferenceWrapper.ipynb)
- Packaging the model into an Edge Configuration Package
  - Notebook [30-CreatePipelinePackage](./notebooks/30-CreatePipelinePackage.ipynb)
- Testing the Edge Configuration Package in local Python environment
  - Notebook [40-TestPipelineLocally](./notebooks/40-TestPipelineLocally.ipynb)
