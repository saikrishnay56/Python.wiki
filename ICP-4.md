1. find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?
**Solution**: correlation tells us about the linear relationship between two variables and correlation between survived and sex is 0.54 which is positive relation but not strong. Here I am attaching a screenshot link of correlation 
https://user-images.githubusercontent.com/77909873/107842671-05fad980-6deb-11eb-9c89-9a45819e9b94.png
 


2.Implement Naïve Bayes method using scikit-learn library
Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)

**Solution:** I have imported pandas as PD and imported GaussianNB mentioned X and Y glass then printed shape of training data and Shape of Testing data printed Accuracy of Naive Bayes GaussianNB on the training set,  Accuracy for naive Bayes in training data is 59% and test data is 39%. Here I am attaching a Screenshot of naive Bayes
https://user-images.githubusercontent.com/77909873/107842716-48bcb180-6deb-11eb-8f24-0f34e949be91.png
 


3.Implement linear SVM method using scikit library
Use the same dataset above
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)


**Solution**: I have imported pandas, model_selection, import matrices and SVM accuracy fro SVM model for SVM model is 51% Here I am Attaching a screenshot of linear SVM read the glass file array will accept only the values used fit function 
https://user-images.githubusercontent.com/77909873/107842728-625df900-6deb-11eb-8edb-2cef3bc57a9b.png

Which algorithm you got better accuracy? Can you justify why?
Explanation: Naive Bayes is efficient compared to SVM for the given data. 
A model which gets an accuracy of more than 80% on training data is considered as a good model for the given data. but in our case, Navis Bayes features point treats them as independent, whereas as SVM looks at the interactions between them to a certain degree. which means naive Bayes is not an ideal algorithm for this data. In order to get good accuracy on training data, we have to try with different models.