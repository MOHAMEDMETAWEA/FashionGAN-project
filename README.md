# FashionGAN

A small generative adversarial network (GAN) that generates 28x28 grayscale clothing images, trained on the Fashion-MNIST dataset.

> **Status:** learning project (notebook). No quantitative evaluation is included; judge the output by the generated samples.

## What is in the repo

- `FashionGAN.ipynb`: loads Fashion-MNIST through `tensorflow_datasets`, scales the images, builds a generator and a discriminator with the Keras Sequential API, trains them with a custom `FashionGAN` model class, and plots the losses and generated images.
- `generatormodel.h5`: saved generator weights.
- `images/`: sample generated images.

## How it works

- Generator: takes a 128-value random vector, reshapes it to 7x7x128 and upsamples with convolution blocks to a 28x28x1 image.
- Discriminator: convolution blocks with LeakyReLU and dropout that output real or fake.
- Training: Adam optimizers (generator 1e-4, discriminator 1e-5), binary cross-entropy loss. The notebook trains for 20 epochs (it notes that about 2000 would be recommended for good results).

## Run

```bash
pip install tensorflow matplotlib tensorflow-datasets ipywidgets
jupyter notebook FashionGAN.ipynb
```

## Tech

Python, TensorFlow/Keras, TensorFlow Datasets, Matplotlib.
