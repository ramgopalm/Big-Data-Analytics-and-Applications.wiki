<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 3</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>

<h3><p>Tasks of this lab assignment:<br></p></h3>

<hr\>
<h3>Task1:</h3>
<p> 1. Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.</p>
<p> 2. Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.</p>
<hr\>

<p>* Source file contains the information of two features related to chimpanzees. They are position corresponding to the chimpanzee in the zoo and second parameter is the sleeping coefficient. Based on out observation, chimpanzees will sleep at some places. So based on the place coefficient, sleeping coefficient will vary. Following two columns of data represent two variables corresponding to chimpanzees. First one is place coefficient and second one is sleeping coefficient</p>

<p align="center"><b>Input file</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/LinearRegression_input.JPG)

<p>* Source code of the Linear Regression Model.</p>
<p align="center"><b>Code</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/LinearRegression_code.JPG)

<p>* Following screenshot indicates the output of linear regression model.</p>

<p align="center"><b>Output file</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/LinearRegression_output.JPG)

<p>* Following screenshot indicates the input file for K-Means Algorithm. This input file specifies the coefficients of sleeping, feeding and playing parameters of chimpanzees. </p>

<p align="center"><b>Input file for K-Means Program.</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/KMeans_input.JPG)

<p>* Following screenshot corresponds to the K-Means Program and I have taken k as 3. Given inputs are the coefficients of sleeping, feeding and playing parameters of chimpanzees and this K-Means algorithms will classify them to 3 classes.</p>

<p align="center"><b>K-Means Source code</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/KMeans_code.JPG)

<p>* Following image shows the output from K-Means algorithm. We can identify the data is classified to three classes. Three classes are 0,1 and 2.I have highlighted the different classes with different colors.</p>

<p align="center"><b>K-Means output</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/KMeans_output.JPG)
<hr\>
<h3>Task 2</h3>
<p>* Build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API.</p>
<hr\>

<p>* I have taken a sample video and i have given this video as input to KeyFrameDetection source file and it divides the frames and identifies major differential frames among all the frames.Following screenshots corresponds to generated frames and generated major frames.</p>

<p align="center"><b>Generated Frames</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/Generated_frames.JPG)


<p align="center"><b>Generated MainFrames</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/Generated_mainframes.JPG)

<p>* Generated Mainframes were given to ImageAnnotation code and by using clarifai api,major contents of the mainframes will be identified.Following is the screenshot of the ImageAnnotation code and it contains clarifai api. Highlighted code indicates the process of saving text from clarifai api to a text file to obtain wordcount summary.</p>

<p align="center"><b>ImageAnnotation source code</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/ImageAnnotation_code.JPG)

<p>* Major contents of the mainframe are identified and displayed on those images in the form of text.</p>

<p align="center"><b>Output from Clarifai api on images</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/Summary_Mainframes.JPG)

<p>* I have saved the major words from clarifai api result to text file and ran word count program on the text file. This word count program will return the count of each word in descending order.Following image is the source code of wordcount program</p>

<p align="center"><b>Word count program for video summary</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/WordCountVideoSummary.JPG)

<p>* Word count program was implemented on the results of clarifai api and the following image corresponds to the text associated with video frames. This summary is shown in the descending order of the words for the given video.</p>

<p align="center"><b>Video Summary</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/VideoSummary.JPG)

</body>