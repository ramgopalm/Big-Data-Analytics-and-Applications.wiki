<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 7</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>


<hr\>
<h2>Task 1:</h2>
<p> Write a spark program for the following Machine Learning Task. 
Create   your   own   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.  </p>
<hr\>

* I have taken animals images and trained the model.
* Training images contains four classes 'elephant','tiger' and 'giraffe'.
* Image classification involves training of images by giving the output labels and based on the training models, we can validate with test data.  
* Following images indicates the training and test images.

<p align="center"><b>Training data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Train_images.JPG)

<p align="center"><b>Test data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Test_images.JPG)

* By using Feature Extraction code, I have extracted the features for both the test and train images. Following images correspond to the features generated for both the train and test images.

<p align="center"><b>Features Generated for Training data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Train_Features.JPG)

<p align="center"><b>Features Generated for Test data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Test_Features.JPG)


* Three image categories are taken in the source code. They are "elephant","giraffe","tiger".

<p align="center"><b>Image Categories</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Categories.JPG)


*  Following images describe the features on video and object detection.

<p align="center"><b>Image features and Object Detection</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Object_detection_3.JPG)


<p align="center"><b>Image features and Object Detection</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Object_detection_2.JPG)


<p align="center"><b>Image features and Object Detection</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Object_detection.JPG)



* I have used both Decision Tree and Random Forest models to test the accuracy of the model. Following images correspond to the accuracy and confusion matrix for both Decision Tree model and Random Forest Model.

<p align="center"><b>Accuracy and Confusion Matrix for Decision Forest Model</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Decision_Tree.JPG)

* Following image corresponds to accuracy and confusion matrix for Random Forest Model.

<p align="center"><b>Accuracy and Confusion Matrix for Random Forest Model</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Random_Forest.JPG)


<hr\>
<hr\>
<h2>Task 2:</h2>
<p> Write an Android application  
1)Image classification (fuzzy) and object detection through the Spark API   
2)Image classification/object detection using Clarifai API https://www.clarifai.com/api </p>
<hr\>
<hr\>

* Following images represent the mobile application for Spark API.

<p align="center"><b>Mobile app for spark</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Android_Spark_1.png)

<p align="center"><b>Mobile app for spark </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Android_Spark_2.png)


* Clarifai API takes input as image and predicts the data related to the given image.I have created an android application for clarifai and taken a random image to predict the output. Following images will show the flow of application.

<p align="center"><b>Input image for the Clarifai API</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Clarifai_input.JPG)

* Following images display the app id and app secret for clarifai api.

<p align="center"><b>App id and Secret </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Clarifai_keys.JPG) 

* I have installed the application on android emulator and following screenshot correspond to the installed application.

<p align="center"><b>Installed application on Emulator</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Screenshot_1488431006.png)



<p align="center"><b>Application Home page</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Screenshot_1488430966.png)

* Following image display the results from clarifai api for the given image.

<p align="center"><b>Results from Clarifai api</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%206/Documentation/Screenshot_1488430917.png)




</body>