<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 5</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>


<hr\>
<h2>Task 1:</h2>
<p> Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained. </p>
<hr\>

* I have taken animals images and trained the model.
* Training images contains four classes 'elephant','tiger','giraffe' and 'lion'. Each class contains 12 images.
* Image classification involves training of images by giving the output labels and based on the training models, we can validate with test data. Training models involves extraction of key features, feature vectors, K-Means clustering and then applying Histograms, random forest models for each image data. 
* Following folder structures indicate the training data for the model.


<p align="center"><b>Training data</b></p>
![]()


* Four image categories are taken in the source code. They are "elephant","giraffe","lion","tiger".

<p align="center"><b>Image Categories</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Image_categories.JPG)

* Generated data was saved under 'features','clusters','clusterCenters','histograms' and 'nbmodel' folders. 

<p align="center"><b>Saved models</b></p>
![]()

* Test data contains the same four classes and each class contains 5 images.

<p align="center"><b>Test Data</b></p>
![]()


* Following confusion matrix and an accuracy of 70% was recorded from this task.

<p align="center"><b>Confusion Matrix and Accuracy</b></p>
![]()

<hr\>
<h2>Task 2:</h2>
<p> Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial. </p>
<hr\>

* To implement the client application for spark, we need to run the server initially. Following screenshot indicates the server running and waiting for the process.

<p align="center"><b>Running Server</b></p>
![]()


* By using superstatic from the command prompt, we can run the web page on server.

<p align="center"><b>Superstatic command </b></p>
![]() 

<p align="center"><b>Client </b></p>
![]()

* Following images indicate the predictions on the client side based on the executions on the server.

<p align="center"><b>Test Data</b></p>
![]()

<p align="center"><b>Test Data</b></p>
![]()

<p align="center"><b>Test Data</b></p>
![]()


* Following image indicates the corresponding output on server console.

<p align="center"><b>Server console</b></p>
![]()

<hr\>
<h2>Task 3:</h2>
<p> Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial. </p>
<hr\>

* To implement the conversation actions api, we need to start by creating a agent in api.ai. Then we need to create the corresponding Intents and Entities for the agent.

<p align="center"><b>Intents on the agent </b></p>
![]()


<p align="center"><b>Entities on the agent </b></p>
![]() 

* After training the model with the video summary requirements, we need to launch the application to the google web simulator. We can check the created application with voice and response in web simulator.Following screenshots indicate the web simulation results of the application.

<p align="center"><b>Video Analyzer on web simulator</b></p>
![]()

<p align="center"><b>Video Analyzer on web simulator</b></p>
![]()

<p align="center"><b>Video Analyzer on web simulator</b></p>
![]()


</body>