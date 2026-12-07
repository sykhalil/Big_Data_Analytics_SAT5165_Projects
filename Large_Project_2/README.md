# Malaria Cell Image Classification Using Convolutional Neural Networks and Apache Spark

## Team Members:
Suha Khalil
Sandra Igboabuchukwu
Noelle Haviland

## Project Overview and Problem Statement
From our Colab notebook: "We propose to classify microscopic red blood cell images as parasitized or uninfected using a convolutional neural network (CNN). The project will combine Apache Spark-based image preparation with TensorFlow/Keras model development, then compare a baseline CNN against an optimized version. The main challenges are variable image dimensions, preventing overfitting, and determining which training choices improve classification performance."

## Dataset
We will use the Malaria dataset containing 27,558 labeled RGB cell images: 13,779 parasitized and 13,779 uninfected. Images have varying dimensions and will be standardized before training. We download the dataset from the following link: https://www.tensorflow.org/datasets/catalog/malaria

## File Structure
* fitted_models: Folder of fitted CNN models from hyperparameter tuning so they can be reused, since the model fitting process took between 22-27 consecutive hours to run each time.
* noelle_results_screenshots: Folder of screenshotted results from the model-tuning section of the project.
* sandra_results_screenshots: Folder of screenshotted results from the preprocessing/EDA section of the project.
* suha_results_screenshots: Folder of screenshotted results from the data splitting, data augmentation, and baseline model fitting section of the project.
* Group 1- Malaria Cells Classification - Suha-Sandra-Noelle.pptx: Our group's presentation.
* malaria_data_partitions.npz: Saved data partitions from fitting the baseline model.
* ml_only_notebook.ipynb: Notebook used by Noelle, used only to fit the 144 CNN models with tuned hyperparameter combinations. **No results other than the model fitting should be considered from this notebook. All results are located in the whole-team notebook.**
* suha_sandra_noelle_large_project_2: The notebook containing the team's full workflow: EDA, preprocessing, data splitting, baseline model fitting, baseline evaluation, hyperparameter tuning (with %%script echo skipping on the model-fitting cell due to unreasonable runtime), model evaluation, and final test-set evaluation on the best model.