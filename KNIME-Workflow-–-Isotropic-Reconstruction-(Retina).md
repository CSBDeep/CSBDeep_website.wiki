This page helps you getting started with the KNIME workflow for the isotropic reconstruction of retina data.


# About the workflow

The workflow consists of the parts _Read Data_, _Data Reconstruction_, and _Visualization_. Apart from that it is organized in `Metanodes` which contain workflows. You can open a Metanode and see the inner workflow by double-clicking on the node.

[[/images/knime/workflow-isonet.png|Workflow Isonet]]

* _Read Data:_ Loads some images and sets variables which control some flexible parts of the workflow like the normalization and tiling. If you want to execute the workflow on different data use the `Image Reader` node to load your images and adjust the values of the variables in the `Java Edit Variable` node.
* _Data Reconstruction:_ Executes the model to reconstruct the data.
  * _Data Preparation:_ Expands the image such that every dimension is a multiple of 4, normalizes the image between the 3rd and 99.8th percentile (The percentiles can be changed in the `Java Edit Variable` node), upsamples the Z dimension where the resolution is low and rotates the image around the Y-axis and around the Z axis.
  * _Model Execution:_ Executes the model on batches of X-Y-planes. The batch-size can be changed in the `Java Edit Variable` node. It is needed to change the batch-size if the Memory consumption is too high.
  * _Cleaning Up:_ Rotates the image back, removes the border by which the image was expanded in the Data Preparation step and adds the input image to the table.
* _Visualization:_ Upsamples the original image with the nearest neighbor so the input image and the prediction have the same size and can be compared side by side.


# Try it

Install and setup KNIME as described in the [Installation Instructions](CSBDeep-in-KNIME-–-Installation).

## Download workflow

Download the workflow [here](https://csbdeep.bioimagecomputing.com/CSBDeep_Isotropic-Reconstruction_Retina.knwf).

## Import workflow into KNIME

Right click on "LOCAL (Local workspace)" in your "KNIME Explorer" and choose "Import KNIME Workflow...":

[[/images/knime/right-click-import.png|Import KNIME Workflow...]]

A dialog will open up, where you can choose the downloaded file and press "Finish":

[[/images/knime/iso/import-dialog.png|Import Dialog]]

The "CSBDeep_Isotropic-Reconstruction-Retina" workflow should now be in you KNIME Explorer. Double click on it to open it.

## Read data

Download [exemplary image data](https://csbdeep.bioimagecomputing.com/exemplary-image-data.zip) or use your own images for the following steps.

To load the data open the inner workflow of the "Read Data" meta node by double-clicking on the node or right-clicking and choosing Metanode->Open.

[[/images/knime/iso/read-data-metanode.png|Read Data Metanode]]

Now, you need to configure the "Image Reader" node. You can either double-click on the node or select it and press <kbd>F6</kbd>.

You will see a file browser where you can navigate through the files on your computer and choose files by selecting them and clicking the "Add Selected" button. On the right side of the window, you can see which files will be loaded. Select the `tribolium.tif` example image and press the "OK" button.

Note: If you choose another very large image or if your computer is not as powerful it is likely that you will get memory issues. See [Out Of Memory Exception / High RAM usage](#out-of-memory-exception--high-ram-usage).

[[/images/knime/iso/read-images-dialog.png|Image Reader Dialog]]

All done. The KNIME workflow is now configured to read the example images. You can close the "Read Data" workflow by closing the tab and return to the main workflow.

[[/images/knime/iso/close-read-data.png|Close Tab]]

## Execute the workflow

* Whole workflow: Click on the green double arrow button in the toolbar or press <kbd>SHIFT</kbd>+<kbd>F7</kbd>
* Single node: Select the node and click on the green arrow button in the toolbar or press <kbd>F7</kbd>

[[/images/knime/iso/execute.png|Executing workflow]]

## View the results

__Compare input and output:__
1. Right-click on the "Image Viewer" node and select "View: Image Viewer"
2. Drag your mouse over the Image column and the Prediction column to compare the input and output beside each other
3. Select the 'Synchronize images?' checkbox
4. At _Renderer Selection_ select 'RGB Image Renderer' to see both channels of the image at once in color (You need to do this for both images).
5. Select the checkbox beside the Z dimension (This will rotate the image such that the Z dimension is displayed on the Y-axis and the Y dimension is displayed on the X-axis)
6. You can now scroll through the X dimension by dragging the X-dimension slider

[[/images/knime/iso/compare-view-yz.png|Compare View Y-Z]]

7. Select the checkbox beside the X dimension (This will rotate the image such that the X dimension is displayed on the X-axis)
8. You can now scroll through the Y dimension by dragging the Y-dimension slider

[[/images/knime/iso/compare-view-xz.png|Compare View X-Z]]

## Extend the workflow

You can use your CARE model by adding a new `TensorFlow Network Reader` node and configure it to load your model. The model can then be connected to the `Model Execution` Metanode.

After the data reconstruction, you can use KNIME to process your images further. KNIME provides many nodes which can do sophisticated data analysis and image processing. You can modify and extend the workflow to solve your task.

You can find nodes and add them to the workflow using the 'Node Repository' and connect them by dragging a data connection from one node to another with your mouse.

More information on how to use KNIME can be found on their website:
* [KNIME - Getting Started](https://www.knime.com/knime)
* [KNIME - Learning Hub](https://www.knime.com/learning-hub)

# Troubleshooting

## Out Of Memory Exception / High RAM usage

If the image processed at once is too large the model will allocate too much memory and fail with an out of memory exception or consume all the available system memory. The workflow solves this problem by processing the image slices in smaller batches.

You can edit the number of slices per batch to fit your machine and data by editing the value of `batch_size` in the `Java Edit Variable` node:

[[/images/knime/iso/tiling-dialog.png|Java Edit Variable Dialog]]

Rules:
* Decrease `batch_size` -> lower memory usage, slower execution
* Increase `batch_size` -> higher memory usage, faster execution
