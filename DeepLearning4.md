# 1. Follow the instruction below and then report how the performance changed.(apply all at once)
•	Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Flatten layer.
•	Dropout layer at 20%.
•	Fully connected layer with 1024 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected layer with 512 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?

# Solution: Yes, the performance improved and the accuracy of the model is 77.75%. Below are the screenshots explaining the details of the source code and the output. Here I've used 25 epochs.


















![](https://user-images.githubusercontent.com/77909873/115101638-82cd3f80-9f63-11eb-84bf-0e0d12d682fa.PNG)






















![](https://user-images.githubusercontent.com/77909873/115101640-82cd3f80-9f63-11eb-8c5f-276e4f25889e.PNG)





















![](https://user-images.githubusercontent.com/77909873/115101641-8365d600-9f63-11eb-8169-429cf696a28f.PNG)








# Output:  

![](https://user-images.githubusercontent.com/77909873/115102427-57008880-9f68-11eb-8966-46358fa4ca75.PNG)






![](https://user-images.githubusercontent.com/77909873/115102437-68e22b80-9f68-11eb-9276-42cada6a2b92.PNG)








![](https://user-images.githubusercontent.com/77909873/115102438-68e22b80-9f68-11eb-8a5b-1a91c1f8a3a0.PNG)






# 2. Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.

# Solution: 

![](https://user-images.githubusercontent.com/77909873/115099404-37ab3080-9f53-11eb-8a08-71df83138c14.png)







![](https://user-images.githubusercontent.com/77909873/115099405-3843c700-9f53-11eb-94a9-931f05e56a5d.png)






![](https://user-images.githubusercontent.com/77909873/115099406-38dc5d80-9f53-11eb-98b8-c47aa4b02651.png)



# Output:
![](https://user-images.githubusercontent.com/77909873/115099499-e18abd00-9f53-11eb-930d-dfb0fec52d3b.png)




![](https://user-images.githubusercontent.com/77909873/115099501-e2235380-9f53-11eb-89ea-a122bcf00f6b.png)







![](https://user-images.githubusercontent.com/77909873/115099502-e2235380-9f53-11eb-9aa2-f122bcaab44b.png)





![](https://user-images.githubusercontent.com/77909873/115099503-e2235380-9f53-11eb-804f-bb610ea78faa.png)





![](https://user-images.githubusercontent.com/77909873/115099504-e2bbea00-9f53-11eb-931d-fff0b11f59fe.png)










# 3. Visualize Loss and Accuracy using the history object





# Accuracy:



 ![](https://user-images.githubusercontent.com/77909873/115099964-13515300-9f57-11eb-930f-66184ada2e63.png)






# Loss: 






![](https://user-images.githubusercontent.com/77909873/115099973-1d735180-9f57-11eb-97f0-010c4fdcb15a.png)







# Conclusion: 

I learnt a lot from this ICP, program 2 was challenging for me to understand. Overall, I got a very good understanding of the CNN model and how the accuracy can be improved.


