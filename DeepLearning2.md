### Question 1
### Plot the loss and accuracy for both training data and validation data using the history object in the source code.

Solution:  

Here I have imported all the required libraries such as NumPy, matplotlib.pyplot and Dense 
```
import numpy as np
import matplotlib.pyplot as plt
from keras.layers import Dense
```
I have plotted the image in grey colour and plot the title as ground truth 

```
plt.imshow(train_images[0,:,:],cmap='gray')
plt.title('Ground Truth : {}'.format(train_labels[0]))
plt.show()
```
converted the value to float  and scaled the data between the values 0 and 1
```
train_data = train_data.astype('float')
test_data = test_data.astype('float')
#scale data
train_data /=255.0
test_data /=255.0
```
created the network with relu and softmax models with dense 512 and 10, Printed the value of loss and accuracy 
```
model = Sequential()
model.add(Dense(512, activation='relu', input_shape=(dimData,)))
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
```
summarized  history for accuracy in loc as upper left 

```
plt.title('model accuracy')
plt.ylabel('accuracy')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
after that summarized history for loss 
```
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('model loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
Loss and Accuracy data plot:

![](https://user-images.githubusercontent.com/77909873/111841643-4e467380-8924-11eb-8680-d46d7ce4fe88.png)
![](https://user-images.githubusercontent.com/77909873/111841795-877ee380-8924-11eb-91bc-8cbe6c08cd99.png)
### Evaluation result on Test Data : Loss = 0.09807536751031876, accuracy = 0.9732000231742859


### Question 2
### Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.

Solution: Imported all the libraries np as numypy and plt as matplotlib.pyplot, Imported test and train data from MNIST.

```
import numpy as np
import matplotlib.pyplot as plt
```
Displayed the first image in the training data and after that plotted train image, colour as blues 
```
plt.imshow(train_images[0,:,:],cmap='Blues')
plt.title('Ground Truth : {}'.format(train_labels[0]))
plt.show()
```
Converted each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature
```
dimData = np.prod(train_images.shape[1:])
train_data = train_images.reshape(train_images.shape[0],dimData)
test_data = test_images.reshape(test_images.shape[0],dimData)
```
convert data to float and scale values between 0 and 1, scale data train data and test data
```
train_data = train_data.astype('float')
test_data = test_data.astype('float')
#scale data
train_data /=255.0
test_data /=255.0
```
created the network with relu and softmax models with dense 512 and 10, Printed the value of loss and accuracy 
```
model.add(Dense(512, activation='relu', input_shape=(dimData,)))
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
```
Evaluated result on test data.
```
[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)
print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))
```
Predicted the unknown data
```
pred = model.predict(test_data[image_index].reshape(1,784))
print("Predicted digit:",pred.argmax())
```
![](https://user-images.githubusercontent.com/77909873/111841950-c1e88080-8924-11eb-9954-d9e38b0e8721.png)

Evaluation result on Test Data : Loss = 0.07812029868364334, accuracy = 0.9793999791145325

### Question 3

### We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.

Solution: Imported all the libraries such as mnist, np as numpy
```
from keras.models import Sequential
from keras.datasets import mnist
import numpy as np
 ```
Evaluated result on test data
```
[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)
print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))

```
loss and accuracy data ploted
```
plt.plot(history.history['accuracy'])
plt.plot(history.history['val_accuracy'])
plt.title('model accuracy')
plt.ylabel('accuracy')
plt.xlabel('epoch')

plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
Loss and Accuracy data plot:

![](https://user-images.githubusercontent.com/77909873/111842270-2dcae900-8925-11eb-8336-8dcdc2cda927.png) 
![](https://user-images.githubusercontent.com/77909873/111842271-2dcae900-8925-11eb-9d01-c47edf70c11c.png)

Evaluation result on Test Data : Loss = 0.13150960206985474, accuracy = 0.9772999882698059

### Question 4
### Run the same code without scaling the images and check the performance?

Solution: Imported all the libraries, after that Imported test and train data from MNIST, Removed Scaling, Processed the data and built the model, Modified the model.
```
from keras.models import Sequential
from keras.datasets import mnist
import numpy as np
import matplotlib.pyplot as plt
from keras.layers import Dense
from keras.utils import to_categorical
model.add(Dense(512, activation='relu', input_shape=(dimData,)))
model.add(Dense(512, activation='relu'))
model.add(Dense(512, activation='tanh'))
model.add(Dense(10, activation='sigmoid'))
model.add(Dense(10, activation='softmax'))
```
After that Evaluated result on test data
```
[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)
print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))
```
### Loss and Accuracy data plot:

![](https://user-images.githubusercontent.com/77909873/111842435-7bdfec80-8925-11eb-9722-490343ccf5c8.png) 
![](https://user-images.githubusercontent.com/77909873/111842436-7bdfec80-8925-11eb-8c16-44e9d5fba1ff.png)

Evaluation result on Test Data : Loss = 0.17955373227596283, accuracy = 0.9631999731063843


          
          








