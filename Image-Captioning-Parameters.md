This wiki page documents how various parameters within the image captioning code affects the code efficiency, accuracy, etc.

Here is a list of each variable with a short description.
* first_N_images (in image_prep.py): This instructs the code to select the first first_N_images of  image_paths from the shuffled set. Approximately each image id has 5 captions associated with it, so that will lead to 30,000 examples.

* Training/validation set split (in data_prep.py): This adjusts the training vs validation set split of the image dataset. The current 80/20 split is probably good enough for now.

* Second edition: Batch_size parameter can be also manipulated.