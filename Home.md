This wiki page documents how various parameters within the image captioning code affects the code efficiency, accuracy, etc.

Here is a list of each variable with a short description.
* first_N_images (within the image_prep.py module): This instructs the code to select the first first_N_images of  image_paths from the shuffled set. Approximately each image id has 5 captions associated with it, so that will lead to 30,000 examples.