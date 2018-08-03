This page describes shortly what you can do to run your own TensorFlow model for data reconstruction in Fiji.

Please be aware that these plugins are currently being updated to match the Python workflow ([src](https://github.com/CSBDeep/CSBDeep), [doc](http://csbdeep.bioimagecomputing.com/doc)).

# Export as SavedModel

You will need to export your trained model as a SavedModel. You can find information on how to do that in the [Python code documentation](https://github.com/CSBDeep/CSBDeep)

If you trained your model in Keras [this](https://gist.github.com/asimshankar/000b8d276f211f972168afa138eb3cc7) GitHub gist will help you to export it as a SavedModel.

# Use the `Run your network` command

You can just execute the `Run your network` command which will allow you to load your saved model as a zip file and execute it on the open image with an arbitrary "image dimensions <-> tensor dimensions" mapping. In theory, this command could handle all kinds of networks, currently we only tested 2D -> 2D and 3D -> 3D image networks. Write us if you have other ideas and need help executing them.

# Write your own command

Take a look at one of our Commands in the CSBDeep Plugin on [GitHub](https://github.com/CSBDeep/CSBDeep_fiji/tree/master/src/main/java/mpicbg/csbd/commands). We are working on simplifying the process of writing custom commands even more. Also have a look at the [scripts](https://github.com/CSBDeep/CSBDeep_fiji/script) to get an idea how to run the Commands from Python / Jython.