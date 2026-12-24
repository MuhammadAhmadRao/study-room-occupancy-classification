# Study-room occupancy classification

Can environmental sensors distinguish an empty study room from one holding one, two or three people? This individual KRR project compares K-nearest neighbors, Gaussian Naive Bayes, Decision Tree, Random Forest and an RBF-kernel SVM on 10,129 observations from a single experimental room.

[Executed notebook](Study_Room_Occupancy_PBL.ipynb) · [Project report (PDF)](Submission/F244607046_KRR_PBL_Report.pdf) · [Complete submission (ZIP)](Submission/F244607046_KRR_PBL_Submission.zip)

## Results

The experiment used the first recording day for training and the next for model selection. Each model was then refitted on all 8,084 December readings and evaluated on 2,045 later readings in January. This split keeps neighboring measurements from the same recording period together.

| Model | January accuracy | January macro-F1 | Mean absolute error (people) |
| --- | ---: | ---: | ---: |
| Decision Tree | 88.3% | 0.548 | 0.297 |
| Random Forest | 88.1% | 0.537 | 0.299 |
| SVM (RBF) | 88.1% | 0.522 | 0.289 |
| Gaussian Naive Bayes | 90.1% | 0.503 | 0.131 |
| K-nearest neighbors | 86.7% | 0.405 | 0.257 |
| Always-empty baseline | 85.6% | 0.308 | 0.386 |

**Decision Tree** led on test macro-F1, the primary comparison metric. **Gaussian Naive Bayes** led on four-class validation macro-F1 (0.983) and was selected for the prototype before testing. It also recorded the highest January accuracy, although it missed every three-person reading. January contains only counts of zero, two and three. Test macro-F1 averages over those three observed counts. [Scores](occupancy_pbl/results/january_metrics.csv) · [Confusion matrices](occupancy_pbl/results/confusion_matrices.png)

## Reproduce the experiment

1. Download the notebook and upload it to Google Colab. Select a Python CPU runtime.
2. Choose **Runtime → Run all**. The notebook downloads the official UCI CSV, checks its SHA-256, tunes the models, compares their predictions and exports the results.
3. For a local run, open the notebook from the repository root in Jupyter. It will reuse the included CSV. The repository includes all five fitted models, so the saved results are available immediately.

The run used Python 3.12.13 and scikit-learn 1.10.0. The run metadata records library versions, feature names, the random seed and the selected settings. [Run metadata](occupancy_pbl/results/run_details.json)

## Project files

| Location | Contents |
| --- | --- |
| [Submission](Submission/) | PDF, editable Word report and the complete submission ZIP |
| [Dataset](occupancy_pbl/Occupancy_Estimation.csv) | Original sensor readings and observed counts |
| [Results](occupancy_pbl/results/) | Timestamped predictions, validation trials, metrics, figures and the motion-sensor experiment |
| [All five fitted models](occupancy_pbl/results/all_five_models.joblib) | Serialized estimators, ordered feature names and class labels |
| [Selected model](occupancy_pbl/results/selected_model.joblib) | Validation-selected Gaussian Naive Bayes pipeline |

## Dataset and attribution

A. Singh and S. Chaudhari (2018), *Room Occupancy Estimation*, UCI Machine Learning Repository. The original CSV is redistributed under Creative Commons Attribution 4.0 International. [Dataset DOI](https://doi.org/10.24432/C5P605) · [Dataset license](https://creativecommons.org/licenses/by/4.0/)

M Ahmad · KRR (CS 383) · National University of Technology
