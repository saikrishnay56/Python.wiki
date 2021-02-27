1. Apply K means clustering in the data set provided below:https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy(You can find data description in this link https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw)
•Remove any null values by the mean.
•Use the elbow method to find a good number of clusters with the KMeans algorithm
•Calculate the silhouette score for the above clustering 

Solution: Imported all the libraries
Found null values in CREDIT_LIMIT and MINIMUM_PAYMENTS features
Replaced those null values with mean by using logic:
data.loc[(data=Credit_Card_Data['MINIMUM_PAYMENTS'].mean()
data.loc[(data=Credit_Card_Data['CREDIT_LIMIT'].mean()

Used the elbow method for finding good k value taken the value as k=9 then the graph is changing slowly
I have calculated the Silhouette score for 9 clusters the value is 0.35340557490130226


2.Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why 
Solution: Apply PCA scale the features
scaler = StandardScaler()
scaler.fit(x)
x_scaler = scaler.transform(x)
#Apply KMeans to PCA, 10 is picked randomly
pca = PCA(4)
x_pca = pca.fit_transform(x_scaler)

The Silhouette score for 9 clusters after scaled 0.22625296806781575

There is no Improvemnt

3.Apply PCA on the same dataset. Apply K-means algorithm on the PCA result and report your observation if the silhouette score improved or not?

Solution:
I have applied PCA and Kmeans
From graph,i have choosen k=5
km = KMeans(n_clusters=5)
km.fit(x_pca)
y_cluster_kmeans = km.predict(x_pca)
score = metrics.silhouette_score(x_pca, y_cluster_kmeans)
print('Silhouette score after applying PCA',score)

Silhouette score after applying PCA 0.3203830388146314


