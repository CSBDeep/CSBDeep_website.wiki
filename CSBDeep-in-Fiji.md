This wiki page explains how you can setup Fiji/ImageJ to execute the example networks on different input data.

See the [Installation Instructions](CSBDeep-in-Fiji-–-Installation) for how to install and setup Fiji for the CSBDeep commands.

# Fiji Commands

The plugin provides a command for every CSBDeep model which are located under `Plugins > CSBDeep`.

1. Open an image, yours or one from our provided dataset
1. Choose a suitable CSBDeep command
1. Wait until all steps of the computation are completed and the result is displayed

You can find more detailed instructions for individual commands below.


## 3D Denoising (Tribolium)

[[/images/fiji/tribolium/input-output.png|Tribolium Fiji]]

See [Fiji Command – 3D Denoising (Tribolium)][command-tribolium]

[command-tribolium]: Fiji-Command-–-3D-Denoising-(Tribolium)

|     Input          |             Output                 |
|--------------------|------------------------------------|
| 3D grayscale image | Prediction as a 3D grayscale image |


## 3D Denoising (Planaria)

[[/images/fiji/planaria/input-output.png|Planaria Fiji]]

See [Fiji Command – 3D Denoising (Planaria)][command-planaria]

[command-planaria]: Fiji-Command-–-3D-Denoising-(Planaria)

|     Input          |              Output                |
|--------------------|------------------------------------|
| 3D grayscale image | Prediction as a 3D grayscale image |


## Surface Projection (Flywing)

[[/images/fiji/flywing/input-output.png|Flywing Fiji]]

See [Fiji Command – Surface Projection (Flywing)][command-flywing]

[command-flywing]: Fiji-Command-–-Surface-Projection-(Flywing)

|     Input          |              Output                |
|--------------------|------------------------------------|
| 3D grayscale image | Prediction as a 2D grayscale image |


## Isotropic Reconstruction (Retina)

[[/images/fiji/retina/input-output.png|Retina Fiji]]

See [Fiji Command – Isotropic Reconstruction (Retina)][command-retina]

[command-retina]: Fiji-Command-–-Isotropic-Reconstruction-(Retina)

|        Input             |                 Output                   |
|--------------------------|------------------------------------------|
| 3D image with 2 channels | Prediction as a 3D image with 2 channels |


## Deconvolution (Microtubules)

[[/images/fiji/tubulin/input-output.png|Microtubules Fiji]]

See [Fiji Command – Deconvolution (Microtubules)][command-tubulin]

[command-tubulin]: Fiji-Command-–-Deconvolution-(Microtubules)

|        Input                      |               Output                |
|-----------------------------------|-------------------------------------|
| 2D grayscale image or time series | Prediction with the same dimensions |
