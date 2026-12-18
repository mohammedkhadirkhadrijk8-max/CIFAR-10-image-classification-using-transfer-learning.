# CIFAR-10 Transfer Learning

Adapt a pretrained VGG network to classify CIFAR-10 images.

[Open in Google Colab](https://colab.research.google.com/github/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/DEEP_L12.ipynb) · [View notebook](DEEP_L12.ipynb)

## Colab T4 benchmark

**84.96% test accuracy** · 8,496 correct out of 10,000 · macro F1 0.8520

A frozen ImageNet VGG16 backbone and a dense classifier trained for five epochs on 40,000 images. Validation on 10,000 images peaked at 85.11% in epoch four. The test score uses epoch five. The most common error was classifying dogs as cats (228 of 1,000 dogs).

[Epoch metrics](training.csv) · [Confusion matrix](confusion.csv) (actual classes by row, predicted classes by column)

The run used revision `a82a7b8`. After evaluation, the sample plot hit a NumPy scalar conversion error. A corrected Colab cell plotted samples and verified the score by counting predictions from the same trained model. The revised notebook includes the plotting fix and checkpoint saving for future runs. No weights are included.

## Running the notebook

Run the cells in order in a fresh Python runtime. Select a GPU runtime. Keras downloads CIFAR-10 and ImageNet weights. The frozen VGG16 backbone processes batches of 32 resized images. The final fifth of the original training split is reserved for validation. The notebook ships without training outputs. Run it to generate metrics for your environment.

## Saving a run

The training cell writes `epochs.csv` and `latest.keras` to the Colab runtime after each epoch. Download both before releasing the runtime. The checkpoint is the most recent epoch, including optimizer state. The evaluation cell uses the final weights. Plotting and evaluation are separate so a plotting issue does not require another training run.
