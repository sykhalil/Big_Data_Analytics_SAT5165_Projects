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

- **`fitted_models/`**: Saved CNN models from hyperparameter tuning, allowing reuse without repeating the computationally expensive training process (approximately 22–27 hours).
- **`noelle_results_screenshots/`**: Screenshots of hyperparameter tuning and model evaluation results.
- **`sandra_results_screenshots/`**: Screenshots of exploratory data analysis (EDA) and preprocessing results.
- **`suha_results_screenshots/`**: Screenshots of data splitting, augmentation, baseline CNN training, and evaluation results.

### Presentation and Reports
- **`Group 1- Malaria Cells Classification - Suha- Sandra- Noelle.pptx`**: Final group presentation covering the project methodology, experiments, and results.
- **`Group 1- Malaria Cells Classification - Suha- Sandra- Noelle.pdf`**: PDF version of the group presentation.
- **`Report_Summary_Sandra.pdf`**: Sandra's individual project report.
- **`Suha_Khalil_Large_project_2_Report.pdf`**: Suha's individual project report.
- **`final_report_noelle.pdf`**: Noelle's individual project report.

### Notebooks and Data
- **`suha_sandra_noelle_large_project_2.ipynb`**: Main notebook containing the complete team workflow: EDA, preprocessing, data splitting, augmentation, baseline CNN training and evaluation, hyperparameter tuning, model comparison, and final test-set evaluation. The computationally expensive model-fitting cell is intentionally skipped using `%%script echo skipping`.
- **`ml_only_notebook.ipynb`**: Notebook used to fit the 144 CNN hyperparameter configurations. Results outside the model-fitting process should not be considered authoritative; final evaluation results are documented in the main team notebook.
- **`extra_experiment.ipynb`**: Notebook containing additional project experiments.
- **`malaria_data_partitions.npz`**: Saved training, validation, and testing partitions used for CNN development and evaluation.
