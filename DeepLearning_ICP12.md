# **Deep Learning Lesson5 : LSTM**

In this ICP we worked on Sentiment analysis of twitter data and the spam detection using the LSTM.

## **Use Case 1: Sentiment Analysis on the Twitter dataset**

### **Saving Model & Predicting value**

For this use case we saved the model and used the saved model to predict the sentiment value of the given tweet.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(27).png)

The input tweet given to the model is

`A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump`

We applied few processing methods on the input tweet like tokenization and converting the text to sequence vectors.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(28).png)

### **Applying GridSearchCV**

We applied the GridSearchCV on the model with params as batch size of 32,64 and the epochs as 1,2 and provided the model as estimator.

**The best score is 0.679006 for the parameters batch_size: 64, epochs: 2**

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(29).png)

## **Use Case 2: Spam Detection**

We applied the same source code on the Spam Dataset by processing the feature and target columns of the Spam Dataset and evaluated the model.** The accuracy of the model is 98.20%.**

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(30).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(31).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(32).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP12/Documentation/Screenshot%20(33).png)

