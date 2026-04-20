# CNN Image Denoising

A comparison of classical denoising baselines and a shallow convolutional neural network for removing Laplacian noise from CIFAR-10 images. The CNN is trained end-to-end to map noisy inputs to clean outputs, with quantitative and qualitative evaluation against traditional methods.

## Techniques

- **Classical Baselines** : Gaussian, box (mean), median, and bilateral filters applied as denoising baselines
- **Shallow CNN Denoiser** : A fully convolutional network (no pooling, no skip connections) trained to remove Laplacian noise from 32x32 RGB images
- **Training Pipeline** : Custom training loop with MSE loss, learning rate scheduling, and PSNR tracking
- **Quantitative Evaluation** : PSNR comparison between noisy input, classical baselines, and the CNN denoiser
- **Qualitative Evaluation** : Side-by-side visual comparisons of denoised outputs

## Tech Stack

- Python
- PyTorch
- NumPy
- Matplotlib
- scikit-image
- torchvision (CIFAR-10 dataset)

## Results

All outputs are embedded in the notebook and render directly on GitHub : open `cnn_image_denoising.ipynb` to see the visualizations.
