# Phone prices and concrete strength

Two supervised learning problems, a classification and a regression. In both, the models are tuned with 5-fold cross-validation and judged on data they have never seen.

![Predicted against actual concrete strength](images/concrete.webp)

## Phone price range

`phone-price.ipynb` classifies 2,000 phones into four price ranges from their specifications, using only four of the 20 features: RAM, battery, and the width and height of the screen in pixels.

| Model | Test accuracy, 4 features | Test accuracy, 14 features |
|---|---|---|
| **SVM (linear)** | **96.75%** | 97.75% |
| Random Forest | 94.00% | 76.75% |
| KNN | 90.25% | 66.50% |

More features are not always better: they help the SVM a little and hurt the other two models a lot.

## Concrete strength

`concrete-strength.ipynb` predicts the compressive strength of 1,030 concrete mixes from their ingredients and age.

| Model | R² | Mean absolute error |
|---|---|---|
| **Gradient Boosting** | **0.925** | **2.99 MPa** |
| SVR | 0.843 | 4.53 MPa |

Both models are less accurate with the strongest mixes, which are also the scarcest in the data.

## Run it

```sh
pip install -r requirements.txt
jupyter lab
```

## Data

Both datasets are included in `data/`:

- *Mobile Price Classification*, a public dataset.
- *Concrete Compressive Strength*, by I-Cheng Yeh, UCI Machine Learning Repository, CC BY 4.0.

Summary and rendered notebooks at [jugabe.dev](https://jugabe.dev/projects/supervised-learning/).
