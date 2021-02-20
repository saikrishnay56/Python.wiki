1.Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).
* for this task you need to plot GaurageArea field and SalePrice in the scatter plot, then check which numbers are anomalies.

Solution: 
import pandas as pd
from pathlib import Path
import matplotlib.pyplot as plt

plt.style.use(style='ggplot')

train = pd.read_csv(Path('./train.csv'))
plt.scatter(train.GarageArea, train.SalePrice, alpha=.5, color='r')
plt.ylabel('Sale Price')
plt.xlabel('Above ground living area')
plt.show()

filter_data = train[(train.GarageArea > 200) & (train.GarageArea < 1100) & (train.SalePrice < 500000)]
plt.scatter(filter_data.GarageArea, filter_data.SalePrice, alpha=.5, color='b')
plt.ylabel('Sale Price')
plt.xlabel('Above ground living area')
plt.show() 

I have imported pandas, matplot and from pathlib imported path after that read csv data, we need to delete(remove) out layer train.GarageArea and train.SalePrice and described functions in the next step filtered out layers and removed out layers. 


2.  2. Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.
Evaluate the model using RMSE and R2 score.
3. Find top 5 most correlated features to the target label(revenue) and then build a model on top of those 5 features. Evaluate the model using RMSE and R2 score and then compare the result with the RMSE and R2 you achieved in question 2

Solution:
import pandas as pd
import numpy as np
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn import linear_model
from collections import Counter
lr = linear_model.LinearRegression()
df = pd.read_csv('data.csv')
columnsToEncode = df.select_dtypes(include=[object]).columns
df = pd.get_dummies(df, columns=columnsToEncode, drop_first=False)

#
X = df.drop(["Id"], axis=1)
#print(X)
y = np.log(df['revenue'])
#print(y)
X_train, X_test, y_train, y_test = train_test_split(
                                    X, y, random_state=42, test_size=.33)


model = lr.fit(X_train, y_train)

##Evaluate the performance and visualize results
print ("R^2 is: \n", model.score(X_test, y_test))
predictions = model.predict(X_test)

print('RMSE is: \n', mean_squared_error(y_test, predictions))
correlation = {}
for i in X.columns:
    correlation[i] = X[i].corr(y)

k = Counter(correlation)
top_5 = [i[0] for i in k.most_common(5)]
top5_features = X[top_5]

X1_train, X1_test, y1_train, y1_test = train_test_split(
                                    top5_features, y, random_state=42, test_size=.33)
model1 = lr.fit(X1_train, y1_train)
print("-------------- Top 5 Features ---------------")
print ("R^2 is: \n", model.score(X1_test, y1_test))
predictions1 = model.predict(X1_test)

print('RMSE is: \n', mean_squared_error(y1_test, predictions1))

I have imported pandas, NumPy linear model read data.csv file Converted string to int I have encoded integers X and Y, the given integer is Y= mX+b in x I dropped ID and in y mentioned revenue Splitting data into train and test Evaluate the performance using R2 and RMSE errors Found top correlated features using top_5 = [i[0] for I in k.most_common(5)], top5_features = X[top_5] loaded in the directory from that top five columns data taken and predicted the output values are from top five columns. here is the output for 2 and 3 programs
Output:
R^2 is: 
 0.10660835456032958
RMSE is: 
 0.20384143167779517
-------------- Top 5 Features ---------------
R^2 is: 
 0.7913644501763737
RMSE is: 
 0.04760349997900652


Conclusion: By using topmost correlated features R^2 error was reduced from 0.10 to 0.79 and RMSE error also reduced from 0.203 t0 0.047

In this lesson, I learned about regressions, Converting a string to int and Finding the correlation


