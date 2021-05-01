# 1. Add one more hidden layer to the autoencoder



Solution: Here, I've added a secret layer that helps in diminishing misfortunes from the given source code. The misfortunes decline from 0.697 to 0.2844




Here I have Imported the libraries& Loaded the information and after that form, the model Passed the information to the Autoencoder model and discovered precision and misfortune, and added callback. what's more, Predicted one picture and could see the haze on the anticipated picture. Plotted approximately a couple of pictures utilizing the model.




![](https://user-images.githubusercontent.com/77909873/116769230-2d5f5b00-aa58-11eb-9540-da99e70851d0.PNG)

















Output:

![](https://user-images.githubusercontent.com/77909873/116769232-2d5f5b00-aa58-11eb-8b54-4610de842432.PNG)






# 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib


Solution:  Made an encoder and decoder model for the expectation on the test information and afterward plotted the pictures from the fashion_mnist information where we got a yield from the decoder model which is compacted.

![](https://user-images.githubusercontent.com/77909873/116769297-a52d8580-aa58-11eb-8846-183c1e0ae329.PNG)











![](https://user-images.githubusercontent.com/77909873/116769298-a5c61c00-aa58-11eb-971a-e8bc088cc052.PNG)










![](https://user-images.githubusercontent.com/77909873/116769299-a5c61c00-aa58-11eb-9930-7698b02e8d5c.PNG)








Output:
![](https://user-images.githubusercontent.com/77909873/116769300-a5c61c00-aa58-11eb-9082-f4d4adccd5ba.PNG)










# 3. Repeat question 2 on the denoisening autoencoder

Solution: We are adding a secret layer to the denoising source code and afterward made and encoder and decoder model for the forecast and plotted reproduced denoised pictures.




![](https://user-images.githubusercontent.com/77909873/116769357-26851800-aa59-11eb-810e-09b8bc4966bc.PNG)








![](https://user-images.githubusercontent.com/77909873/116769358-271dae80-aa59-11eb-9590-4cd892ebe87f.PNG)









![](https://user-images.githubusercontent.com/77909873/116769359-271dae80-aa59-11eb-9148-765862721828.PNG)






![](https://user-images.githubusercontent.com/77909873/116769360-271dae80-aa59-11eb-8088-f3348b13f791.PNG)








![](https://user-images.githubusercontent.com/77909873/116769361-27b64500-aa59-11eb-8564-c33fb2103321.PNG)





# 4. plot loss and accuracy using the history object

Solution: Here same as it is with program 3. But, made  Plots for the model accuracy and model loss for the first 10 epochs.


![](https://user-images.githubusercontent.com/77909873/116769435-bc20a780-aa59-11eb-99bf-dacd5dfb8d9f.PNG)









![](https://user-images.githubusercontent.com/77909873/116769436-bcb93e00-aa59-11eb-9385-d5974e7ef562.PNG)













![](https://user-images.githubusercontent.com/77909873/116769437-bcb93e00-aa59-11eb-96a0-ee81b721f77c.PNG)












![](https://user-images.githubusercontent.com/77909873/116769438-bcb93e00-aa59-11eb-8421-6bc53471705d.PNG)












![](https://user-images.githubusercontent.com/77909873/116769439-bd51d480-aa59-11eb-8b1b-f01307e974d5.PNG)









![](https://user-images.githubusercontent.com/77909873/116769440-bd51d480-aa59-11eb-8138-144d70c3c39f.PNG)










![](https://user-images.githubusercontent.com/77909873/116769441-bd51d480-aa59-11eb-96f2-ff7529813bc5.PNG)








# Accuracy: 



![](https://user-images.githubusercontent.com/77909873/116769565-be373600-aa5a-11eb-8156-158791bf07e6.png)





# Loss: 


![](https://user-images.githubusercontent.com/77909873/116769566-be373600-aa5a-11eb-92c7-4b1013476437.png)








Conclusion: In this ICP I found out about the utilization of autoencoders for decreasing the measurements and denoising autoencoders, plotted the information, and model misfortune and exactness.