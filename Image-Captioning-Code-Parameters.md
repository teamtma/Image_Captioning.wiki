This wiki page documents how various parameters within the image captioning code affects the code efficiency, accuracy, etc.

Here is a list of each variable with a short description.
* first_N_images (in image_prep.py): This instructs the code to select the first first_N_images of  image_paths from the shuffled set. Approximately each image id has 5 captions associated with it, so that will lead to 30,000 examples.

* Training/validation set split (in data_prep.py): This adjusts the training vs validation set split of the image dataset. The current 80/20 split is probably good enough for now.

* optimizer & loss_object current: adam --data_prep

* Second edition: Batch_size parameter can be also manipulated.

* changing keras applications, current:  inceptionV3 --image_process

* System configuration parameters. I would like to know what each does. (from data_prep.py): BATCH_SIZE, BUFFER_SIZE, embedding_dim, units, vocab_size, features_shape, attention_features_shape

* figsize values in eval.py   (figsize=(10, 10))

* resize parameter in eval.py    resize(attention_plot[l], (8, 8))

* Image resize parameter in image_process.py    tf.image.resize(img, (299, 299))

* batch size in image_process.py    num_parallel_calls=tf.data.experimental.AUTOTUNE).batch(4)

* top_k in main.py

* EPOCHS in main.py

* all the batch sizes of 64 in model.py

* max_to_keep from checkpoints in model.py
