# Machine-Learning_11
This repository consist of different Machine Learning algorithms, applied on similar example sets. 


## Complete ML Algorithm → Dataset Mapping

* Titanic Dataset — [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic?utm_source=chatgpt.com)
* Iris Dataset — [UCI Iris Dataset](https://archive.ics.uci.edu/dataset/53/iris?utm_source=chatgpt.com)
* Adult Census Income Dataset — [UCI Adult Dataset](https://archive.ics.uci.edu/dataset/2/adult?utm_source=chatgpt.com)
* California Housing Dataset — [Scikit-Learn California Housing Dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html?utm_source=chatgpt.com)
* Bike Sharing Dataset — [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset?utm_source=chatgpt.com)
* Mall Customers Dataset — [Kaggle Mall Customers Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python?utm_source=chatgpt.com)
* MNIST Dataset — [MNIST Database](https://yann.lecun.com/exdb/mnist/?utm_source=chatgpt.com)
* Fashion-MNIST Dataset — [Fashion-MNIST Official Site](https://github.com/zalandoresearch/fashion-mnist?utm_source=chatgpt.com)
* CIFAR-10 Dataset — [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html?utm_source=chatgpt.com)
* Credit Card Fraud Detection Dataset — [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud?utm_source=chatgpt.com)
* Online Retail Dataset — [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail?utm_source=chatgpt.com)
* Air Passengers Dataset — [AirPassengers Dataset Repository](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv?utm_source=chatgpt.com)
* MovieLens Dataset — [MovieLens Dataset Collection](https://grouplens.org/datasets/movielens/?utm_source=chatgpt.com)
* SMS Spam Collection Dataset — [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection?utm_source=chatgpt.com)
* Gymnasium (Reinforcement Learning Environments) — [Gymnasium Documentation](https://gymnasium.farama.org/?utm_source=chatgpt.com)
* CartPole Environment — [CartPole Documentation](https://gymnasium.farama.org/environments/classic_control/cart_pole/?utm_source=chatgpt.com)
* MountainCar Environment — [MountainCar Documentation](https://gymnasium.farama.org/environments/classic_control/mountain_car/?utm_source=chatgpt.com)
* FrozenLake Environment — [FrozenLake Documentation](https://gymnasium.farama.org/environments/toy_text/frozen_lake/?utm_source=chatgpt.com)


## Supervised Learning

### Linear Models

| Algorithm             | Best Dataset               |
| --------------------- | -------------------------- |
| Linear Regression     | California Housing Dataset |
| Polynomial Regression | California Housing Dataset |
| Ridge Regression      | California Housing Dataset |
| Lasso Regression      | California Housing Dataset |
| ElasticNet            | California Housing Dataset |
| Logistic Regression   | Titanic Dataset            |

---

### Distance-Based Models

| Algorithm          | Dataset                    |
| ------------------ | -------------------------- |
| KNN Classification | Iris Dataset               |
| KNN Regression     | California Housing Dataset |

---

### Probabilistic Models

| Algorithm               | Dataset                     |
| ----------------------- | --------------------------- |
| Gaussian Naive Bayes    | Iris Dataset                |
| Multinomial Naive Bayes | SMS Spam Collection Dataset |
| Bernoulli Naive Bayes   | SMS Spam Collection Dataset |

---

### Support Vector Machines

| Algorithm  | Dataset                     |
| ---------- | --------------------------- |
| Linear SVM | Adult Census Income Dataset |
| Kernel SVM | Iris Dataset                |
| SVR        | California Housing Dataset  |

---

### Tree-Based Models

| Algorithm                | Dataset                    |
| ------------------------ | -------------------------- |
| Decision Tree Classifier | Titanic Dataset            |
| Decision Tree Regressor  | California Housing Dataset |
| CART                     | Titanic Dataset            |

---

### Ensemble Methods

| Algorithm         | Dataset                     |
| ----------------- | --------------------------- |
| Random Forest     | Adult Census Income Dataset |
| Extra Trees       | Adult Census Income Dataset |
| Bagging           | Titanic Dataset             |
| AdaBoost          | Titanic Dataset             |
| Gradient Boosting | California Housing Dataset  |
| XGBoost           | Adult Census Income Dataset |
| LightGBM          | Adult Census Income Dataset |
| CatBoost          | Adult Census Income Dataset |

---

# Unsupervised Learning

### Clustering

| Algorithm                | Dataset                |
| ------------------------ | ---------------------- |
| K-Means                  | Mall Customers Dataset |
| MiniBatch K-Means        | Mall Customers Dataset |
| Hierarchical Clustering  | Mall Customers Dataset |
| Agglomerative Clustering | Mall Customers Dataset |
| DBSCAN                   | Mall Customers Dataset |
| OPTICS                   | Mall Customers Dataset |
| Mean Shift               | Mall Customers Dataset |
| Gaussian Mixture Model   | Mall Customers Dataset |
| Spectral Clustering      | Mall Customers Dataset |
| BIRCH                    | Mall Customers Dataset |

---

### Dimensionality Reduction

| Algorithm     | Dataset       |
| ------------- | ------------- |
| PCA           | MNIST Dataset |
| Kernel PCA    | MNIST Dataset |
| Sparse PCA    | MNIST Dataset |
| Truncated SVD | MNIST Dataset |
| ICA           | MNIST Dataset |
| t-SNE         | MNIST Dataset |
| UMAP          | MNIST Dataset |

---

### Anomaly Detection

| Algorithm            | Dataset                             |
| -------------------- | ----------------------------------- |
| Isolation Forest     | Credit Card Fraud Detection Dataset |
| Local Outlier Factor | Credit Card Fraud Detection Dataset |
| One-Class SVM        | Credit Card Fraud Detection Dataset |
| Elliptic Envelope    | Credit Card Fraud Detection Dataset |

---

# Deep Learning

### Feed Forward Networks

Dataset:

* Adult Census Income Dataset

Practice:

* MLP
* Deep Neural Networks
* Batch Normalization
* Dropout

---

### Computer Vision

Dataset:

* MNIST Dataset

Then move to:

* Fashion-MNIST
* CIFAR-10

Algorithms:

* CNN
* ResNet
* EfficientNet
* Transfer Learning

---

### Sequence Models

Dataset:

* Air Passengers Dataset

Algorithms:

* RNN
* LSTM
* GRU
* Seq2Seq

---

# Reinforcement Learning

Traditional datasets don't apply.

Use environments:

* Gymnasium
* CartPole
* MountainCar
* FrozenLake

Algorithms:

* Q-Learning
* SARSA
* DQN
* PPO
* A2C
* DDPG

---


