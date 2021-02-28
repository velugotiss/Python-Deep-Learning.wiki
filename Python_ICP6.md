
# **KMeans Clustering**

In this ICP, we implemented the KMeans clustering on the dataset provided by scaling ,applying PCA on the data and compared the scores in each case.

## KMeans Model on Raw Data

We replaced the null values in the data with mean and then determined the number of clusters using the Elbow algorithm.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(945).png)
![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(946).png)



Then we implemented the KMeans clustering alogorithm with the value determined from above method.

Once the model is trained and predicted the clusters, we calculated the scores using the silhouette score method.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(947).png)

## KMeans Model on Scaled Data

Now we implemented scaling on the data using StandardScaler method and then repeated the same procedure to calculate the score.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(948).png)


## KMeans Model after Applying PCA on raw data

Now we implemented PCA on the data and repeated the same procedure to calculate the score.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(949).png)


## KMeans Model after Applying PCA on Scaled data

Now we implemented PCA on the scaled data and repeated the same procedure to calculate the score.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(950).png)


## Comparison of scores and Visualizing the results:
 
After implementing the models and calculating the scores, we compared the four results and the observed that the score with PCA is more than the score with raw data.

![](https://github.com/velugotiss/Python-Deep-Learning/blob/main/ICP6/Documentation/Screenshot%20(951).png)

**Conclusion:**

In this ICP we learnt about on clustering techniques like Clustering using KMeans and Dimension reduction using PCA to attain the results we use KMeans Clustering and Data Analysis

