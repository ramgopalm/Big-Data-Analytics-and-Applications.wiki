<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 4</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>


<hr\>
<h2>Task:</h2>
<p> 1. Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained. 
In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem .</p>
<hr\>

* I have taken animals images and trained the model.
* Training images contains four classes 'elephant','tiger','giraffe' and 'lion'. Each class contains 12 images.
* Following folder structures indicate the training data for the model.

<p align="center"><b>Training data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Training_data.JPG)


* Four image categories are taken in the source code. They are "elephant","giraffe","lion","tiger".

<p align="center"><b>Image Categories</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Image_categories.JPG)

* Extracted the image descriptors and applied K-Means clustering algorithms for the extracted descriptors.

<p align="center"><b>K-Means Implementation</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Kmeans.JPG)

* Based on the generated clusters, Histograms were generated. After the generation of histograms, Decision tree algorithm was applied on the data to save the decision tree model.

<p align="center"><b>Decision Tree Implementation</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Decision_tree.JPG)

* Generated data was saved under 'features','clusters','clusterCenters','histograms' and 'decisiontree' folders. 

<p align="center"><b>Saved models</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Generated_models.JPG)

* Test data contains the same four classes and each class contains 5 images.

<p align="center"><b>Test Data</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Test_data.JPG)

* For each and every image in test data, we will predict the image category based on the trained model.After running the test data on the trained model, following results were recorded.

<p align="center"><b>Results</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Overall_output.JPG)

* Following confusion matrix and an accuracy of 70% was recorded from this task.

<p align="center"><b>Confusion Matrix and Accuracy</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%204/Documentation/Confusion_matric_and_accuracy.JPG)


</body>