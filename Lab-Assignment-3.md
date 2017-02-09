<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 3</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>

<h3><p>Tasks of this lab assignment:<br></p></h3>

<h3>Task1:</h3>
<p> 1. Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.</p>
<p> 2. Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.</p>


<p>* Source code of the use case.</p>
<p align="center"><b>Code</b></p>
![]()

<p>* Source file contains the orders information. It contains mailid, country and state code. We are concerned only with customer mail id from the given data.</p>

<p align="center"><b>Input: Orders file</b></p>
![]()

<p>* Following line indicates the file opening through sparkcontext object.</p>

<p align="center"><b>Opening file</b></p>
![]()

<p>* Applied three different transformations on RDDs. They are map, reduceByKey and sortBy.</p>
<p>* map(): It maps the customer mail id to 1 by splitting the each line in file based on tab separation.</p>
<p>* reduceByKey(): It reduces the pairs based on keys.</p>
<p>* sortBy(): It sorts the RDD based on the value.</p>

<p align="center"><b>Transformations</b></p>
![]()

<p>* Applied two actions on the RDDs.</p>
<p>* SaveAsTextFile(): It saves the rdd to a text file.</p>
<p>* first(): It returns the first key value pair from sorted RDD.</p>

<p align="center"><b>Actions</b></p>
![]()

<p>* Following image shows the sorted file based on maximum number of orders from a customer.</p>

<p align="center"><b>Sorted File</b></p>
![]()

<p>* Following image shows the output printed on console with customer with more number of orders.</p>

<p align="center"><b>Action output on console.</b></p>
![]()

<p>* Use case explained in map reduce format below.</p>

<p align="center"><b>use case in map reduce format</b></p>
![]()


</body>