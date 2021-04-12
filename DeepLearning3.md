# 1.In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

# Solution: There are not many but few corrections in the code in order to make it up and running. Firstly, after uploading the CSV file, I corrected the path for the file in pd.read_csv. Secondly, the dense layer needs input_dim, the no of words in the tokenizer is 2000 so I set the input_dim to 2000. Classification is already sigmoid. Lastly, evaluated the test and printed it.

```
from keras.models import Sequential
from keras import layers
from keras.preprocessing.text import Tokenizer
import pandas as pd
from sklearn import preprocessing
from sklearn.model_selection import train_test_split
```

I have imported all the libraries which I need here, some of them are pandas as pd, imported layers from keras, from sklearn import preprocessing, from sklearn.model_selection import train_test_split.

```
df = pd.read_csv('/imdb_master.csv',encoding='latin-1')
print(df.head())
```
read csv file from imdb_master.csv and after that printed 
``` 
tokenizer = Tokenizer(num_words=2000)
tokenizer.fit_on_texts(sentences)
#getting the vocabulary of data
sentences = tokenizer.texts_to_matrix(sentences)
le = preprocessing.LabelEncoder()
y = le.fit_transform(y)
X_train, X_test, y_train, y_test = train_test_split(sentences, y, test_size=0.25, random_state=1000)
```

In next step tokenizing data with num_words=2000, text as sentence. and y=le.fit_transform(y), test size as 0.25 and random state as 1000

```
model = Sequential()
model.add(layers.Dense(300,input_dim= 2000, activation='relu'))
model.add(layers.Dense(3, activation='sigmoid'))
model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])
history=model.fit(X_train,y_train, epochs=5, verbose=True, validation_data=(X_test,y_test), batch_size=256)
test_loss, test_acc = model.evaluate(X_test, y_test)
print(test_acc)
```
Taken model as Sequential, layers AS Dense300,input_dim= 2000, activation='relu and in next step chnaged to layers as Dense3, activation as sigmoid and printed test accuracy. The no: of neurons in the output layer should be equal to the no: of equivalent unique values in the column label which is equal to 3.




# 2.Add embedding layer to the model, did you experience any improvement?
# Solution: Firstly, imported the necessary libraries for embedding and flatten from Keras. To ensure, that all sequences in a list have the same length, imported and used pad_sequences from Keras. preprocessing. Used max_review_len variable (splits and checks max length) and inputted as a parameter to pad_sequences. Vocab_size is the length of maxed common number plus one and also used as input_dim for the dense parameter. Added embedded layer for model and evaluated, printed it. 

Here same as it is with the first program But added embedding layer, The changes are Accuracy for the training data keep on increasing, where loss keeps on decreasing
```
from keras.models import Sequential
from keras import layers
from keras.preprocessing.text import Tokenizer
import pandas as pd
from sklearn import preprocessing
from sklearn.model_selection import train_test_split
from keras.preprocessing.sequence import pad_sequences
from keras.layers import Embedding, Flatten

df = pd.read_csv('/imdb_master.csv',encoding='latin-1')
print(df.head())

sentences = df['review'].values
y = df['label'].values


le = preprocessing.LabelEncoder()
y = le.fit_transform(y)

#tokenizing data
tokenizer = Tokenizer(num_words=2000)
tokenizer.fit_on_texts(sentences)
#getting the vocabulary of data

max_review_len = max([len(s.split()) for s in sentences])
vocab_size = len(tokenizer.word_index)+1

sentences = tokenizer.texts_to_matrix(sentences)
padded_docs = pad_sequences(sentences, maxlen=max_review_len)

X_train, X_test, y_train, y_test = train_test_split(padded_docs, y, test_size=0.25, random_state=1000)


model = Sequential()
model.add(Embedding(vocab_size, 50, input_length=max_review_len))
model.add(Flatten())
model.add(layers.Dense(300,input_dim=vocab_size, activation='relu'))
model.add(layers.Dense(3, activation='sigmoid'))
model.compile(loss='sparse_categorical_crossentropy',optimizer='adam',metrics=['acc'])
history=model.fit(X_train,y_train, epochs=5, verbose=True, validation_data=(X_test,y_test), batch_size=256)

test_loss, test_acc = model.evaluate(X_test, y_test)
print(test_acc)
```

# 3. Apply the code on 20_newsgroup data set we worked in the previous classes
# from sklearn.datasets import fetch_20newsgroups
# newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)


# Solution: 


```
from keras.models import Sequential
from keras import layers
from keras.preprocessing.text import Tokenizer
import pandas as pd
from sklearn import preprocessing
from sklearn.datasets import fetch_20newsgroups
from sklearn.model_selection import train_test_split
from keras.preprocessing.sequence import pad_sequences
from keras.layers import Embedding, Flatten
```

I have imported all the libraries which I need here, some of them are pandas as pd, from sklearn import preprocessing, from sklearn.model_selection import train_test_split.

```
categories = ['alt.atheism', 'sci.space']
df = fetch_20newsgroups(subset='train', shuffle=True, categories=categories)
sentences=df.data
y=df.target
```
Here, loaded the file name and data from the 20newsgroups dataset. Loaded the list of category names. Shuffled the data and performed the same necessary operations as done earlier. imported the necessary libraries for embedding and flatten from Keras. Imported and used pad_sequences from Keras. preprocessing. 

``` 
max_review_len = max([len(s.split()) for s in sentences])
vocab_size = len(tokenizer.word_index)+1
```
Used max_review_len variable (splits and checks max length) and inputted as a parameter to pad_sequences. Vocab_size is the length of maxed common number plus one and also used as input_dim for the dense parameter. Evaluated the model and printed it.


# Conclusion: In this ICP I learnt about embedding layer in Keras, word embedding, preparing data for embedding also used fetch_20newgroups function with the embedded layers.
