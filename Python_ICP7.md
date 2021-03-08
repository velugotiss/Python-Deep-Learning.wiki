# **Natural Language Processing**

In this ICP, we worked on the text processing using the Natural Language Tool Kit which provides different modules for different functionalities.

## **Task 1 : SVM Classifier**

After preparing the training and testing data, we transformed the data using the TF-IDF vectorizer and then trained the SVM model with the data.

Later we predicted the output using the testing data and calculated the Accuracy score.

We compared these results with Multinomial NB model, TF-IDF with Bigram range and also passing the argument stop_words as "English".

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(952).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(953).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(954).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(955).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(956).png)

**From above image we can the score is better with SVM when compared to Multinomial NB model.**

## **Task 2: Implementing NLP features:**

We used the Beautiful soup to scrape the Google page of wikipedia and stored the result in a input file and performed the NLP features like Tokenization, POS, Stemming, Lemmatization, Trigram, Named Entity Recognition on the data.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(957).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(958).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(959).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(960).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(961).png)

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP7/Documentation/Screenshot%20(962).png)

**Conclusion:**

In this ICP we learnt on text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model. Learning these features will help us for more meaningful project as document classification, spelling corrector, document summarization, etc.