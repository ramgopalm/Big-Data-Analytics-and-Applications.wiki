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
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Training_data.JPG)


* Four image categories are taken in the source code. They are "elephant","giraffe","lion","tiger".

<p align="center"><b>Image Categories</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Image_categories.JPG)

* Generated data was saved under 'features','clusters','clusterCenters','histograms' and 'nbmodel' folders. 

<p align="center"><b>Saved models</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Generated_models.JPG)

* Test data contains the same four classes and each class contains 5 images.

<p align="center"><b>Test Data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Test_data.JPG)


* Following confusion matrix and an accuracy of 70% was recorded from this task.

<p align="center"><b>Confusion Matrix and Accuracy</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/confusion_matrix_accuracy.JPG)

<hr\>
<hr\>
<h2>Task 2:</h2>
<p> Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial. </p>
<hr\>
<hr\>

* To implement the client application for spark, we need to run the server initially. Following screenshot indicates the server running and waiting for the process.

<p align="center"><b>Running Server</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Running_server.JPG)


* By using superstatic from the command prompt, we can run the web page on server.

<p align="center"><b>Superstatic command </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/superstatic_command.JPG) 

<p align="center"><b>Client </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/webpage_running_on_server.JPG)

* My training model has an accuracy of 70%, so there were some wrong predictions as well.Following images indicate the predictions on the client side based on the executions on the server.

<p align="center"><b>Elephant Prediction</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Elephant_prediction.JPG)

<p align="center"><b>Wrong Prediction: Tiger as Lion</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Tiger_as_lion.JPG)


<p align="center"><b>Giraffe Prediction</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Giraffe_prediction.JPG)

<p align="center"><b>Lion Prediction</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Lion_prediction.JPG)


* Following image indicates the corresponding output on server console.

<p align="center"><b>Server console</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Output_on_server.JPG)

<hr\>
<hr\>
<h2>Task 3:</h2>
<p> Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial. </p>
<hr\>
<hr\>


* To implement the conversation actions api, we need to start by creating a agent in api.ai. Then we need to create the corresponding Intents and Entities for the agent.

<p align="center"><b>Intents on the agent </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Intents_created.JPG)


<p align="center"><b>Entities on the agent </b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/entities_created.JPG)
 
* Generated JSON data while training the model.

<p align="center"><b>JSON data from the application</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/Json_data.JPG)

* After training the model with the video summary requirements, we need to launch the application to the google web simulator. We can check the created application with voice and response in web simulator.Following screenshots indicate the web simulation results of the application.

<p align="center"><b>Video Analyzer on web simulator</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/VideoAnalyzer.JPG)

<p align="center"><b>Video Analyzer on web simulator</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/VideoAnalyzer_nature_count.JPG)

<p align="center"><b>Video Analyzer on web simulator</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%205/Documentation/VideoAnalyzer_summary.JPG)


</body>