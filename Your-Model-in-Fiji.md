This page describes shortly what you can do to run your own TensorFlow model for data reconstruction in Fiji.

Please be aware that these plugins are currently being updated to match the Python workflow ([src](https://github.com/CSBDeep/CSBDeep), [doc](http://csbdeep.bioimagecomputing.com/doc)).

# Export as SavedModel

You will need to export your trained model as a SavedModel. You can find information on how to do that in the [TensorFlow programmer's guide](https://www.tensorflow.org/programmers_guide/saved_model#apis_to_build_and_load_a_savedmodel)

If you trained your model in Keras [this](https://gist.github.com/asimshankar/000b8d276f211f972168afa138eb3cc7) GitHub gist will help you to export it as a SavedModel.

# Use the `Generic network` command

You can just execute the `Generic network` command which will allow you to load your saved model as a zip file and execute it on the open image with an arbitrary "image dimensions <-> tensor dimensions" mapping.

# Write your own command

Take a look at one of our Commands in the CSBDeep Plugin on [GitHub](https://github.com/frauzufall/CSBDeep_fiji/). For example [`NetTribolium.java`](https://github.com/frauzufall/CSBDeep_fiji/blob/master/src/main/java/mpicbg/csbd/commands/NetTribolium.java) or [`NetProject.java`](https://github.com/frauzufall/CSBDeep_fiji/blob/master/src/main/java/mpicbg/csbd/commands/NetProject.java).

TODO update links