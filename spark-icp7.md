## PROBLEM STATEMENT:

1. To implement following algorithms using MLlib in spark. Here we use the given dataset in the problem statement.

          a.Naïve Bayes

          b.Decision Tree

          c.Random Forest

2. To perform k-means clustering on the given dataset.

3. To perform linear Regression and Logistic Regression on the given dataset.

## TOOLS USED: 

To proceed with this icp, tools used are Pycharm (Pyspark).

## QUESTION 1 approach:

a) Naive Bayes algorithm-

In this algorithm, the prediction is based on probability of the features. Initially, new data is given as input to the naive bayes classifier which outputs the type of classifier that is necessary for that particular dataset.

The following snippet shows the code for the naive bayes algorithm.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/naive1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/naive2.PNG?raw=true)

The following snippet shows the output of the naive bayes classifier.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/naiveop.PNG?raw=true)

b) Decision tree algorithm-

In this algorithm, it follows a tree structure. Initially, the dataset that is considered is the root node. Then comes the next level, the leaf node which consists of class labels with predicted class value.

The following snippet shows the code for the decision tree algorithm

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/decision1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/decision2.PNG?raw=true)

The following snippet shows the output of the decision tree algorithm

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/decisionop.PNG?raw=true)  

## QUESTION 2 approach:

K-Means Clustering - In this method, it works with the centroids which acts as the starting point of the cluster. Then happens the optimization of the position of the centroid.

The following is the dataset used for solving this.

https://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008


The following snippet shows the code for the k-means clustering.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/kmeans1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/kmeans2.PNG?raw=true)

The following snippet shows the output of k-means clustering

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/kmenasop.PNG?raw=true)

## QUESTION 3 approach:

Linear Regression - Here, the dataset is fed as the input and the assumption here is that the vector and the dependant variables are linear.

The following snippet shows the code for the linear regression

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/linear1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/linear2.PNG?raw=true)

The following snippet shows the output of the linear regression

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/linearregop1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/linearregop2.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/linearregop3.PNG?raw=true)

Logistic Regression - Here, the dependent variable would be binary. This explains the relation between the dependent variable which is binary and the independent variable.

The following snippet shows the code for logistic regression

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/logistic1.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/logistic2.PNG?raw=true)

The following snippet shows the output for logistic regression

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP7/documentation/logisticop.PNG?raw=true)

## REFERENCES:

* https://www.statisticssolutions.com/what-is-logistic-regression/

* https://machinelearningmastery.com/naive-bayes-classifier-scratch-python/





