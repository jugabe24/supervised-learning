# Phone prices and concrete strength

A classification and a regression problem, tuned with cross-validation and judged on unseen data.

![Predicted against actual concrete strength](images/concrete.webp)

- **Phone price range:** a linear SVM reaches 96.75% test accuracy with four features.
- **Concrete strength:** Gradient Boosting reaches an R² of 0.925 and a mean absolute error of 3 MPa.

- `phone-price.ipynb`: SVM, Random Forest and KNN to classify 2,000 phones by price range.
- `concrete-strength.ipynb`: SVR and Gradient Boosting to predict the strength of 1,030 concrete mixes.

```sh
pip install -r requirements.txt
jupyter lab
```

Data, included in `data/`: *Mobile Price Classification*, a public dataset, and *Concrete Compressive Strength* by I-Cheng Yeh, UCI Machine Learning Repository, CC BY 4.0.

Summary and rendered notebooks at [jugabe.dev](https://jugabe.dev/projects/supervised-learning/).
