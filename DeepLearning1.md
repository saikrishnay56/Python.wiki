1.Use the use case in the class:
a.Add more Dense layers to the existing code and check how the accuracy changes.

Solution: I have imported pandas, sequential from keras.models after that from Keras.layers imported Dense and Activation and imported warnings
from dataset imported train_test_split from sklearn.model

import pandas
from keras.models import Sequential
from keras.layers.core import Dense, Activation
import warnings
warnings.filterwarnings('ignore')

# load dataset
from sklearn.model_selection import train_test_split
import pandas as pd


After that read dataset from diabetes.csv and printed data set. Taken text size as 0.52 and random state as 78. 

dataset = pd.read_csv("diabetes.csv", header=None).values
# print(dataset)
import numpy as np
X_train, X_test, Y_train, Y_test = train_test_split(dataset[:,0:8], dataset[:,8],test_size=0.52, random_state=78)
dataset = pd.read_csv("diabetes.csv", header=None).values
# print(dataset)
import numpy as np
X_train, X_test, Y_train, Y_test = train_test_split(dataset[:,0:8], dataset[:,8],
                                                    test_size=0.52, random_state=78)



Created a model with Dense, Input_dim, Activation taking dense as different values, Added layers and done compilation and printed accuracy

np.random.seed(155)
my_first_nn = Sequential() # create model
my_first_nn.add(Dense(20, input_dim=8, activation='relu')) # hidden layer
my_first_nn.add(Dense(80, input_dim=8, activation='relu')) # hidden layer
my_first_nn.add(Dense(180, input_dim=8, activation='relu')) # hidden layer
my_first_nn.add(Dense(1800, input_dim=8, activation='relu')) # hidden layer

my_first_nn.add(Dense(1, activation='sigmoid')) # output layer
my_first_nn.compile(loss='binary_crossentropy', optimizer='adam')
my_first_nn_fitted = my_first_nn.fit(X_train, Y_train, epochs=100, verbose=0,
                                     initial_epoch=0)
print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, Y_test, verbose=0))



2.Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.

3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
from sklearn.preprocessing import StandardScaler

sc = StandardScaler()


Solution:
 I have imported pandas, sequential from keras.models after that from Keras.layers imported Dense and Activation and imported seaborn as sns. 

import pandas
from keras.models import Sequential
from keras.layers.core import Dense, Activation
import seaborn as sns
import matplotlib.pyplot as plt


In the next step loaded dataset read Breas canser.csv file printed dataset. classes = ['Benign', 'Malignant'], 

# load dataset
import pandas as pd
dataset = pd.read_csv("Breas Cancer.csv")
# print(dataset)

classes = ['Benign', 'Malignant']

X = dataset.iloc[:, 2:32].values
y = dataset.iloc[:, 1].values


In the next step Encoded categorical data from sklearn.preprocessing import LabelEncoder labelencoder_X_1 = LabelEncoder() y = labelencoder_X_1.fit_transform(y)and printed the y value.


# Encoding categorical data
from sklearn.preprocessing import LabelEncoder
labelencoder_X_1 = LabelEncoder()
y = labelencoder_X_1.fit_transform(y)
print(y)


After that from sklearn.model_selection imported train_test_split in the values mentioned text size as 0.52 and random state as 0. 

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.52, random_state = 0)


From sklearn.preprocessing imported  StandardScaler tahen sc as = StandardScaler() and X_train and X_test as X_train = sc.fit_transform(X_train), X_test = sc.transform(X_test), 

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.52, random_state = 0)

from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)



after that created a model using Dense, input dimension and activation, Added layers and done compilation and printed accuracy 

my_first_nn = Sequential() # create model
my_first_nn.add(Dense(8, input_dim=30, activation='relu')) # hidden layer
my_first_nn.add(Dense(20, input_dim=30, activation='relu')) # hidden layer
my_first_nn.add(Dense(50, input_dim=30, activation='relu')) # hidden layer
my_first_nn.add(Dense(1, activation='sigmoid')) # output layer
my_first_nn.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
my_first_nn_fitted = my_first_nn.fit(X_train, y_train, epochs=100, verbose=0,
                                     initial_epoch=0)
print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, y_test, verbose=0))


