# Linear Discriminant Analysis (LDA) on the Iris Dataset

This project demonstrates **Linear Discriminant Analysis (LDA)** on the classic Iris dataset. The notebook covers data preprocessing, model training, evaluation, and visualizations of the dataset in a reduced-dimensional space.

-----

## Setup & Installation

To get started, clone the repository and install the required dependencies:

```bash
git clone https://github.com/your-username/LDA-Iris.git
cd LDA-Iris
pip install -r requirements.txt
```

Alternatively, you can manually install the packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn datasets
```

-----

## Usage

You can run the notebook by opening it with Jupyter:

```bash
jupyter notebook lda_iris.ipynb
```

You can also upload and run it directly on [Google Colab](https://colab.research.google.com/).

-----

## Results

### Model Performance

  * **Accuracy**: The model achieved an accuracy of approximately 100% on the test set.
  * **Confusion Matrix**: The confusion matrix shows perfect predictions across all classes.
    ```
    [[10  0  0]
     [ 0 10  0]
     [ 0  0 10]]
    ```
  * **Classification Report**: The classification report indicates perfect precision, recall, and F1-scores for all species.

-----

### Visualizations

*( plot)*
![LDA Scatter](https://github.com/mridul249/APR_Assignment_1/blob/main/image.png)

####  Explained Variance Ratio

Shows how much variance each discriminant captures.

*(plot)*
![LDA Variance](https://github.com/mridul249/APR_Assignment_1/blob/main/variance-barplot.png)


-----

## Key Learnings

  * **LDA** is a powerful dimensionality reduction technique that works by maximizing **class separability**.
  * For a dataset with *k* classes, LDA can create at most *k − 1* discriminant axes.
  * On the Iris dataset, which has three species (*k* = 3), LDA effectively transforms the 4-dimensional features into a 2-dimensional space, achieving **perfect separation**.

-----

## References

  * [Scikit-learn: Linear Discriminant Analysis](https://scikit-learn.org/stable/modules/lda_qda.html)
  * [HuggingFace Iris Dataset](https://huggingface.co/datasets/scikit-learn/iris)