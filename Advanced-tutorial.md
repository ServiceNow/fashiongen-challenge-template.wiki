# Introduction
To be able to easily run your model in a reproducible way, we have built a template that we run on our evaluation platform.
This template uses [docker](www.docker.com) and [docker-compose](https://docs.docker.com/compose) to implement an easy to use interface to generate images. 
The `docker-compose.yml` configuration file defines a service using your model to generate images conditioned on the text found in the `data` directory in the `results` directory.
Before you run the code you should build your container with `docker-compose`:
```
    docker-compose build generate
```
To run your project use the `generate` service with `docker-compose`:
```
    docker-compose run --rm generate
```
You will find the results in the `results` folder.

If you can run your model on your local machine, you are ready to submit!

# Structure of the template
## Tree: 
```bash
.
├── Dockerfile
├── README.rst
├── data
│   └── dummy_input.csv
├── docker-compose.yml
├── model.py
├── requirements.txt
├── results
│   └── README.rst
└── run.py

2 directories, 8 files
```
The `Dockerfile` and `docker-compose.yml` help define the environment and the interface. In the `data` directory, there is a placeholder for the real text data that we use at evaluation time. The format is similar to the test file we mount in the container for evaluation. The `results` directory is used to save the generated images. To evaluate your model we uses the images saved in this folder.

The `model.py` file loads the model and define how the `run.py` will interact with it. The `run.py` file run the model and save the images in the `results` folder.

# Configure your environment in the `Dockerfile`
## General info
The evaluation system will build the image using this file prior to generating images.
Because we run cpu instances when we run the evaluate service, make sure that you are installing **cpu versions** of the libraries when it applies (for example if you use tensorflow). If you don't, the evaluation will fail.
We run an ubuntu based image in this template but you can use any public image as a base.
## Python versions
We install commonly used versions of python for you to easily choose the version suited for your needs.
```
RUN add-apt-repository -y ppa:deadsnakes/ppa && \
    apt-get update && \
    apt-get -y install \
        python2.7 \
        python3.5 \
        python3.6 \
        python2.7-dev \
        python3.5-dev \
        python3.6-dev
```
When your code works and if you want to reduce the size of the docker image, remove the python versions you are not using.
## Python packages
To install python dependencies, we use the `requirements.txt` file.
```
ADD ./requirements.txt /tmp/requirements.txt
RUN pip2.7 install --no-cache-dir -r /tmp/requirements.txt && \
    pip3.5 install --no-cache-dir -r /tmp/requirements.txt && \
    pip3.6 install --no-cache-dir -r /tmp/requirements.txt
```
You can define most of the python libraries using this file. However, if you need to install packages directly in the `Dockerfile` feel free to modify it and include the dependencies you need.

## All other binaries needed to run your code (like weights of your models)
For all other binaries you need to download, please include the logic in the build phase of your container.
We block inbound and outbound traffic when we run your container. Here is an example of how to download the weights of the model we use in the `gan` branch of the template.
```
# Download model weights
RUN mkdir /temp_model && \
    cd /temp_model && \
    wget 'https://github.com/tboquet/deep-learning-models/releases/download/v0.1alpha/dcgan_generator_128_128.h5'
```

You are good to go, if you can build your image on your local machine using `docker-compose` with this command:
```
    docker-compose build generate
```
## CPU vs GPU
We also recommend to use this template to train your models. Most of the time, you will want to use a GPU for training. To do so, you can create a new `Dockerfile.gpu` configuration file, a new `requirements-gpu.txt`, and a new service in your `docker-compose.yml` configuration. Your `Dockerfile.gpu` can for example use the base: 
```
FROM tensorflow/tensorflow:1.7.1-devel-gpu-py3
```
And your `docker-compose.yml` configuration can be extended with a new service:
```
version: '2'

services:
    generate:
        image: fashiongen-challenge-template
        build: .
        volumes:
            - ./data:/data
            - .:/srv/app
            - ./results:/results
        stdin_open: true
        tty: true
    train:
        image: fashiongen-challenge-template-gpu
        build:
          context: .
          dockerfile: Dockerfile.gpu
        volumes:
            - path/to/data:/data
```
We recommend you to use [nvidia-docker](https://github.com/NVIDIA/nvidia-docker) that will take care of mounting the targeted devices in your container.

## Modelization
The best way to insert your model in the template is to look at the `gan` branch of this github repo.
Prior to writing the code to load your architecture and the weights of your model in the template, you can create a new github repo and create a release to attach and upload the weights of the model you need to load. It's an easy alternative to make the weights of your model available. When you have a new set of weights you are stisfied with, create a new release! It will also help you keep track of your model runs.

The `run.py` file implements these steps:
1. load the text needed to generate the images
2. instantiate a trained model
2. generate the images given the text
3. save the images

The `model.py` file implements these steps:
1. load the architecture of your model
2. load the weights of your model
3. implement a function or method to generate images given a text description

Of course, you can change the logic, the only thing we need to evaluate your model is a `run.py` that will generate images in the `results` folder.

If you have any question related to those steps please contact us at fashion-gen@elementai.com.