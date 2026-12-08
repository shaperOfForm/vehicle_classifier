# Vehicle Classifier

A computer vision final project that detects object regions in a still image and classifies each region as a car, truck, or airplane.

## Project files

- `final_project.ipynb` — model training, evaluation, image processing, and object classification workflow.
- `best_model.zip` — trained TensorFlow SavedModel, available in the repository's [Releases](https://github.com/shaperOfForm/vehicle_classifier/releases).

## Classes

| Label | Class |
| --- | --- |
| 0 | Car |
| 1 | Truck |
| 2 | Airplane |

## Run the notebook

The notebook was developed for Google Colab. Open `final_project.ipynb` in Colab or Jupyter and install the libraries it imports: TensorFlow/Keras, OpenCV, NumPy, and Matplotlib.

The training cells expect the course dataset archives `car.zip`, `truck.zip`, and `airplane.zip`. Those datasets are not included in this repository. Upload or download the archives in the notebook environment and adjust the extraction paths if needed. The saved model is available from the release for inference without retraining.

The notebook also uses a separate test image for its object detection demonstration; provide an image and update the image path in the relevant cell.

## Load the saved model

Download and extract `best_model.zip` from the Releases page, then load the SavedModel directory:

```python
import tensorflow as tf

model = tf.keras.models.load_model("best_model.tf")
```

## Model release

The model is about 253 MB. It is distributed as a release asset instead of a regular Git file so users can download it without Git LFS.