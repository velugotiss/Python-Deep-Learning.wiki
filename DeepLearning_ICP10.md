# Deep Learning Lesson3 : Word Embedding

In this ICP we worked on applying word embedding layer to the Sequential Keras model to analyze the text.

## Use Case : Sentiment Analysis on the IMDB dataset

## Task 1: Mistakes in the Source Code

There are three mistakes in the given source code.

The input dimension value is missing and since we have 2000 number words, the input_dim is given as 2000.

The output neurons should be 3 as there are three values in the target column of dataset.

The activation function should be Softmax as it works better for the Multi class classification compared to Sigmoid.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1000).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1001).png)

## Task 2: Applying the Embedding Layer

We applied the one embedding layer and observed the Loss and Accuracy values. The Loss value decreased from 2.94 to 1.54 and Accuracy value dropped from 0.50 to 0.48.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1002).png)
![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1003).png)

## Task 3: Use Case : 20_newsgroup data set

We applied the same process for the News group dataset and calculated the Accuracy and Loss values.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1004).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1005).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1006).png)

## Bonus:

### Task 1: Loss and Accuracy Curve

We plotted the loss and accuracy curve for all the models.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1007).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1008).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1009).png)

## Task 2: Predicting the Sample data

We provided a sample test data to model and predicted the value using the predict class method, compared with the actual value.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1010).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/DL-ICP10/Documentation/Screenshot%20(1011).png)




