1.In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

Solution: 

```
from keras.models import Sequential
from keras import layers
from keras.preprocessing.text import Tokenizer
import pandas as pd
from sklearn import preprocessing
from sklearn.model_selection import train_test_split
```

I have imported all the libraries which i need here, some of them are pandas as pd, imported layers from keras, from sklearn import preprocessing, from sklearn.model_selection import train_test_split.

```
df = pd.read_csv('/imdb_master.csv',encoding='latin-1')
print(df.head())
```
read csv file from imdb_master.csv and after that printed 






The no: of neurons in the output layer should be equal to the no: of equivalent unique values in the column label which is equal to 3




2.Add embedding layer to the model, did you experience any improvement?
Solution:
