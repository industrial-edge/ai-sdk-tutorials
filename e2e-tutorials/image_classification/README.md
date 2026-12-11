<!-- SPDX-FileCopyrightText: Siemens AG 2021. -->
<!-- SPDX-License-Identifier: MIT -->

# AI SDK Image Classification project template

This is a machine learning project intended to create an image classification pipeline running on AI Inference Server.
The project example is designed to be extracted into a folder and the example notebooks executed in an interactive Python notebook editor such as Jupyter lab or Visual Studio Code.

The example demonstrates the three stages of deploying a model to AI Inference Server, such as

- Creating a model embedded in inference wrapper
- Packaging the model into an Edge Configuration Package
- Testing the Edge Configuration Package in local Python environment

There are also additional examples that show how to create a pipeline that utilizes GPU in AI Inference Server, as well as how you can test it locally if you have GPU access on your machine.

_Hint: This readme is available both as HTML and Markdown. You can view the HTML version in any browser, even if you have no software with Markdown rendering capabilities installed. We recommend using the Markdown version if you have a notebook editor, as most of these let you navigate the links to the notebooks of the template directly._

# Set up the environment for running the notebooks

We assume that Jupyter Lab or another notebook editor is already installed on your machine.

We recommend that you run the notebooks using the `image_classification` ipython kernel from the `image_classification` Python environment.

The following commands show how to set up such an environment on Linux.
If you are using Windows, please find the minor differences in the comments.

You can choose your preferred Python environment manager to create the separate Python environment.
We show an example using `venv`.

```bash
# via venv assuming Python 3.13 is installed on path {PYTHON_HOME_3.13}
{PYTHON_HOME_3.13}/bin/python -m venv {ENV_DIR}/image_classification
{ENV_DIR}/image_classification/bin/activate  # on Windows, 'activate.bat' can be found in folder 'Scripts' instead of 'bin'

```

Once the environment is created and activated you need to install required packages including AI SDK and ipykernel.
These packages must be installed at the same time for pip's dependency resolution to work correctly.

Finally, register an ipykernel for running the notebooks.

```bash
pip install ipykernel -r requirements.txt  # use requirements_cuda.txt if you have GPU acceleration and want to use it in the relevant notebooks.

python -m ipykernel install --user --name image_classification --display-name "Python (image_classification)"
```

# Execute the notebooks to package your model

Now the notebooks can be explored and executed in your notebook editor.
Please make sure that you select the `image_classification` kernel to execute the AI SDK Image Classification notebooks.

### 1. Build and train a classification model

The notebook [10-CreateClassificationModel.ipynb](notebooks/10-CreateClassificationModel.ipynb) helps you to create a training set from your image set, build a classification model based on a pre-trained Tensorflow model and train the model with the created training set.

### 2. Create an Inference Wrapper

The notebook [20-CreateInferenceWrapper.ipynb](notebooks/20-CreateInferenceWrapper.ipynb) shows you how to create an inference wrapper that serves as an entrypoint to your model. \
The notebook shows how the entrypoint implements the following tasks:

- use an ImageSet class to deal with standard payloads from Vision Connector Application (VCA)
- create ImageSet output for the component to enable image visualization on the user interface of AI Inference Server (AI IS)

### 3. Package for deployment

Before you can bring the model to the shopfloor, an edge package must be created with all of the content necessary for executing the model on an Industrial Edge device.
This package can be created with the notebook [30-CreatePipelinePackage.ipynb](notebooks/30-CreatePipelinePackage.ipynb), or [31-CreatePipelinePackageWithGPU](notebooks/31-CreatePipelinePackageWithGPU.ipynb) if you want to build a package that can utilize GPU.
The notebook showcases how to:

- receive ImageSet payload from VCA
- create and export a pipeline package for AI Inference Server

### 4. Test your packaged pipeline locally in Python

Test the created edge config package in a local simulated runtime environment to eliminate as many problems as possible without leaving your Python development environment. This is shown in [40-TestPipelineLocally.ipynb](notebooks/40-TestPipelineLocally.ipynb). Use [41-TestPipelineLocallyWithGPU](notebooks/41-TestPipelineLocallyWithGPU.ipynb) if you want to test the package created with GPU access in [31-CreatePipelinePackageWithGPU](notebooks/31-CreatePipelinePackageWithGPU.ipynb).

### 5. Test your packaged pipeline on an Industrial Edge device

The how-to guide [22-test-on-edge-device](../../howto-guides/22-test-on-edge-device.md) provides means to exercise your pipeline on an AI Inference Server running on an Industrial Edge device.

# Directory structure

The directory structure is based on [Cookiecutter Data Science](https://drivendata.github.io/cookiecutter-data-science/).

```text
├── README.md                         <- This guide for running the image classification example.
├── entrypoint.py                     <- CPU/TFLite entrypoint used by 30-CreatePipelinePackage.ipynb.
├── entrypoint_tf.py                  <- GPU/TensorFlow entrypoint used by 31-CreatePipelinePackageWithGPU.ipynb.
├── requirements.txt                  <- Python dependencies for the standard notebook flow.
├── requirements_cuda.txt             <- Additional dependencies for the GPU-enabled notebook flow.
├── runtime_requirements.txt          <- Runtime dependencies bundled into the standard deployment package.
├── runtime_requirements_cuda.txt     <- Runtime dependencies bundled into the GPU deployment package.
├── data
│   ├── raw/                          <- Input images and other original assets.
│   └── processed/                    <- Prepared data sets generated for training and testing.
├── models                            <- Classification models trained by 10-CreateClassificationModel.ipynb.
├── notebooks
│   ├── 10-CreateClassificationModel.ipynb
│   ├── 20-CreateInferenceWrapper.ipynb
│   ├── 30-CreatePipelinePackage.ipynb
│   ├── 31-CreatePipelinePackageWithGPU.ipynb
│   ├── 40-TestPipelineLocally.ipynb
│   └── 41-TestPipelineLocallyWithGPU.ipynb
├── packages                          <- Output folder for generated edge packages, checksums, and reports.
└── src
    ├── utils.py                      <- Shared utility functions used by the example.
    ├── vision_classifier.py          <- CPU/TFLite inference wrapper implementation.
    └── vision_classifier_tf.py       <- GPU/TensorFlow inference wrapper implementation.
```
