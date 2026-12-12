CNN FLOWER IMAGE CLASSIFICATION

This project uses TensorFlow and Keras to classify flower photos into five classes: daisy, dandelion, roses, sunflowers, and tulips.

DATA
The notebook downloads the TensorFlow flower_photos dataset (3,670 images). It uses 2,936 images for training and 734 for validation. Images are resized to 128 x 128 pixels and normalized to values between 0 and 1.

MODEL
The CNN has three convolution and pooling stages, followed by a 128-unit dense layer, dropout, and a five-class softmax output.

TRAINING AND RESULTS
The model is trained for 10 epochs with the Adam optimizer, sparse categorical cross-entropy loss, and accuracy metric. The recorded validation accuracy is 71.39%. Training accuracy reaches 89.88%. The rising validation loss near the end suggests overfitting.

INSTALLATION
Install Python, then run:

python -m pip install tensorflow matplotlib numpy jupyter

RUN
1. Start Jupyter with: jupyter notebook
2. Open CNN_Model_for_Image_Classification_Assignment.ipynb.
3. Run the notebook cells from top to bottom.

The notebook downloads the dataset, trains and evaluates the model, displays sample predictions and training curves, and saves the model as flower_photos.cnn.keras.

FILES
- CNN_Model_for_Image_Classification_Assignment.ipynb: project notebook
- Assignment 9_CNN Model.pdf: assignment brief
- flower_photos.cnn.keras: trained model created when the notebook is run

The notebook evaluates on a validation set; it does not report results from a separate test set.
