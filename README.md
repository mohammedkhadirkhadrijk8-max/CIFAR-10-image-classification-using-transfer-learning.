# CIFAR-10 Transfer Learning

Adapt a pretrained VGG network to classify CIFAR-10 images.

[Open in Google Colab](https://colab.research.google.com/github/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/DEEP_L12.ipynb) · [View notebook](DEEP_L12.ipynb)

## Running the notebook

Run the cells in order in a fresh Python runtime. Select a GPU runtime. Keras downloads CIFAR-10 and ImageNet weights. The frozen VGG16 backbone processes batches of 32 resized images. The final fifth of the original training split is reserved for validation. The saved interruption comes from the earlier full-array implementation. Rerun training to obtain fresh metrics.
