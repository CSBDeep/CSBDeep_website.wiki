This page helps you getting started with the Fiji command for isotropic reconstruction on Retina images.


# About the Command

The command can be used to perform an isotropic reconstruction on two-channel 3D images of Retina. In the background, a TensorFlow model is downloaded and applied to rotated and upsampled versions of the image and the results are combined by calculating the geometric mean of them.

# Try it

Install and setup Fiji as described in the [Installation Instructions](CSBDeep-in-Fiji-–-Installation).

## Open an image

Download [exemplary image data](https://csbdeep.bioimagecomputing.com/exemplary-image-data.zip) or use your own images for the following steps.

Start Fiji and open an image by choosing a file on your computer.

For this model, the image must be a 3D two-channel image with the axis X, Y, Channel, and Z.


## Run the Command

To run the model choose `Plugins > CSBDeep > Demo > Isotropic Reconstruction - Retina`. A new window with parameters will pop up.

* __Number of tiles:__ Number of tiles the image is split into to prevent memory issues. Increase this value if the Fiji process uses too much memory and _Batch size_ is already at 1.
* __Overlap between tiles:__ How much the tiles overlap. 32 is a good value to prevent border artifacts if _Number of tiles_ is greater than 1.
* __Scale Z:__ The size of one pixel in the Z dimension.
* __Batch size:__ Number of 2D planes executed in parallel. Decrease this number if the Fiji process uses too much memory.

[[/images/fiji/retina/parameter.png|Parameter Window]]

After that, the command will run. A new window will pop up which informs you about the status of the execution.

[[/images/fiji/progress.png|Progress Window]]

## Interpret the Results

The command will output two images: called 'result' and 'control':
* __result:__ The location parameter &mu; of a Laplace distribution. Can be interpreted as the reconstructed image.
* __control:__ The scale parameter b of a Laplace distribution. This value is high if the network was less sure about the real value of the image.

___NOTE: The control image is currently not shown by the plugin.___

See the supplemental material for more detailed information.

[[/images/fiji/retina/output.png|Output]]

To get a better overview of the result you can:
* _Display both channels:_ Open `Image > Color > Channels Tool...` and choose `Composite`.
* _Adjust the color balance:_ Open `Image > Adjust > Color Balance...` and click on `Auto` for both channels.
* _Display orthogonal views:_ Choose `Image > Stacks > Orthogonal Views`.

[[/images/fiji/retina/output_2.png|Output]]

# Troubleshooting

## Out of memory exception/ high memory usage

If the image processed at once is too large the model will allocate too much memory and fail with an out of memory exception or consume all the available system memory. The plugin solves this problem by tiling the image into multiple smaller images and merging them again after the model was executed.

You can decrease the number of images processed in parallel by setting a lower value for the parameter 'Batch size'.

## Slow execution

Running the model is computationally expensive and will take some time. Try the following things to speed it up:
* __Use a GPU:__ Neural networks can be executed much more efficiently on GPUs.

  If you have access to a more or less powerful Nvidia GPU you should use it. See [Installation Instructions - GPU support](CSBDeep-in-Fiji-–-Installation#gpu-support)

  The progress window will display a warning if you do not use a GPU:
  [[/images/fiji/progress-with-warning.png|Progress with Warning]]

* __Use a more powerful computer:__ If you have access to a powerful computer use it rather than your laptop.
