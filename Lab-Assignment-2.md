<body>
<h3 align="center"><b>Big Data Analytics and Applications Lab Assignment 2</b></h3>
<hr\>
<b>Class Id:</b> 23 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>

<h3><b>Objective:</b></h3>
<h3><p>Tasks of this lab assignment:<br></p></h3>

<p>-> Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm.</p>

<h3><b>Use Case:</b></h3>

<p>* Processed orders information of a ecommerce website and performed actions and transformations on the given data to sort the orders based on number of orders per customer. Also to retrieve the customer with maximum number of orders. </p>

<p>* Following screenshots will explain the flow of the use case.</p>

<p>* Source code of the use case.</p>
<p align="center"><b>Code</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Code.JPG)

<p>* Source file contains the orders information. It contains mailid, country and state code. We are concerned only with customer mail id from the given data.</p>

<p align="center"><b>Input: Orders file</b></p>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/orders_file.JPG)

<p>* Following line indicates the file opening through sparkcontext object.</p>

<p align="center"><b>Opening file</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Opening_file_code.jpg)

<p>* Applied three different transformations on RDDs. They are map, reduceByKey and sortBy.</p>
<p>* map(): It maps the customer mail id to 1 by splitting the each line in file based on tab separation.</p>
<p>* reduceByKey(): It reduces the pairs based on keys.</p>
<p>* sortBy(): It sorts the RDD based on the value.</p>

<p align="center"><b>Transformations</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Transformations_code.jpg)

<p>* Applied two actions on the RDDs.</p>
<p>* SaveAsTextFile(): It saves the rdd to a text file.</p>
<p>* first(): It returns the first key value pair from sorted RDD.</p>

<p align="center"><b>Actions</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Actions_code.jpg)

<p>* Following image shows the sorted file based on maximum number of orders from a customer.</p>

<p align="center"><b>Sorted File</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Sorted_file.JPG)

<p>* Following image shows the output printed on console with customer with more number of orders.</p>

<p align="center"><b>Action output on console.</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Print_first_element.JPG)

<p>* Use case explained in map reduce format below.</p>

<p align="center"><b>use case in map reduce format</b></p></br>
![](https://github.com/ramgopalm/Big-Data-Analytics-and-Applications/blob/master/Lab%20Assignment%202/Documentation/Flow_Diagram.JPG)


</body>