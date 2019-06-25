
### BIGDATA PROGRAMMING

### LAB ASSIGNMENT – 1

### TEAM – 9

**TEAM MEMBER - 1:**

          Name – Sai Divya Chennupati

          Class id – 3

          Github link: https://github.com/saidivyachennupati/BigdataProgramming/tree/master/Hadoop/Lab/documentation

**TEAM MEMBER - 2:**

          Name – Navya Gonuguntla

          Class id – 8

          Github link: https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/tree/master/LAB-1




## PROBLEM 1

### Objective

Implementation of Map Reduce algorithm for finding Facebook common Friend’s problem and run the Map Reduce job on Apache Hadoop. Show your implementation through map-reduce diagram.


### Approach

Let us consider the given example for implementing the map-reduce algorithm for the given problem statement.

Let the user and friend list be as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/INPUT%20TABLE.JPG?raw=true)


The steps that are followed in order to achieve the map-reduce algorithm are:

1.	Input phase – Here, all the corresponding inputs are categorized from all the inputs that are considered.

2.	Splitting phase – the input data that is given is split into separate cells, each with one input.

3.	Map phase – considering the splits in the previous phase, mapper will divide the data into key, value pairs.

      The corresponding pairs are:

      a)  For Ant -> Bat Cat Dog

               (Ant Bun) -> Bun Cat Dog

               (Ant Cat) -> Bun Cat Dog

               (Ant Dog) -> Bun Cat Dog

      b)   For Bun -> Ant Cat Dog Egg)

               (Ant Bun) -> Ant Cat Dog Egg

               (Bun Cat) -> Ant Cat Dog Egg

               (Bun Dog) -> Ant Cat Dog Egg

               (Bun Egg) -> Ant Cat Dog Egg

      c)   For Cat ->Ant Bun Dog Egg

               (Ant Cat) -> Ant Bun Dog Egg

               (Bun Cat) -> Ant Bun Dog Egg

               (Cat Dog) -> Ant Bun Dog Egg

               (Cat Egg) -> Ant Bun Dog Egg

      d)   For Dog -> Ant Bun Cat Egg

                (Ant Dog) -> Ant Bun Cat Egg

                (Bun Dog) -> Ant Bun Cat Egg

                (Cat Dog) -> Ant Bun Cat Egg 
                                       
                (Dog Egg) -> Ant Bun Cat Egg

e)	For Egg -> Bun Cat Dog 

                (Bun Egg) -> Bun Cat Dog
                                        
                (Cat Egg) -> Bun Cat Dog

                (Dog Egg) -> Bun Cat Dog

4.	Shuffling phase – grouping of values with respective keys is done which is fed as input to reducer. So, the grouping is as follows:

                                        (Ant Bun) -> (Ant Cat Dog Egg) (Bun Cat Dog)

                                        (Ant Cat) -> (Ant Bun Dog Egg) (Bun Cat Dog)

                                        (Ant Dog) -> (Ant Bun Cat Egg) (Bun Cat Dog)

                                        (Bun Cat) -> (Ant Bun Dog Egg) (Ant Cat Dog Egg)

                                        (Bun Dog) -> (Ant Bun Cat Egg) (Ant Cat Dog Egg)

                                        (Bun Egg) -> (Ant Cat Dog Egg) (Bun Cat Dog)

                                        (Cat Dog) -> (Ant Bun Cat Egg) (Ant Bun Dog Egg)

                                        (Cat Egg) -> (Ant Bun Dog Egg) (Bun Cat Dog)

                                        (Dog Egg) -> (Ant Bun Cat Egg) (Bun Cat Dog)

5.	Reducer phase – based on the grouped data, intersection is performed.

                        This can be illustrated as:

                            For (Ant Bun) -> (Ant Cat Dog Egg) (Bun Cat Dog) – the output at reducer phase will be (Ant Bun) -> (Cat Dog). This means that (Ant Bun) has (Cat Dog) as common friends.

                         Similarly, the other outputs are:

                                        (Ant Cat) -> (Bun Dog)

                                        (Ant Dog) -> (Bun Cat)

                                        (Bun Cat) -> (Ant Dog Egg)

                                        (Bun Dog) -> (Ant Cat Egg)
 
                                        (Bun Egg) -> (Cat Dog)
 
                                        (Cat Dog) -> (Ant Bun Egg)

                                        (Cat Egg) -> (Bun Dog)

                                        (Dog Egg) -> (Bun Cat)

### Workflow

1.	MAPPER CLASS 

                      The following snippet shows the mapper class where splitting is done using a delimiter ‘tab’, Based on the integer values in the input A and B, keys are given as either (A, B) or (B, A). Splitting is done based on the user and the friends list.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/MAP.PNG?raw=true)

2.	REDUCER CLASS

                   The following snippet shows the reducer class where the grouping of data is performed depending on the previous key value pairs obtained. 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/REDUCE.PNG?raw=true)

3.	MAIN METHOD

              The following snippet shows the main method, which combines the mapper and the reducer classes. 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/MAIN.PNG?raw=true)

### Configuration

The pom.xml file configuration is as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/xml1.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/xml2.JPG?raw=true)

### Parameters

The following snippet shows the input consideration

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/INPUT.PNG?raw=true)


The following snippet shows the obtained output

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/OUTPUT.PNG?raw=true)

### Evaluation and discussion

In order to find the mutual friends among the friends list, Hadoop map reduce is very helpful and efficient. All the data is grouped together and reduce operation is used in order to filter the data.

### Contributions

We are a team of two. We divided the work equally but both of us have sound knowledge about the entire assignment as we collaborated throughout the completion of this lab assignment. For the first two Map-Reduce programs, we collaborated and worked on code. 

•	Navya worked on the logic and coding of map function. 
•	Divya worked on reduce function logic and subsequent coding.

### Conclusion

The representation of map reduce model for the mutual friends’ problem is as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/mapreduce%201q.JPG?raw=true)

### References

•	http://stevekrenzel.com/finding-friends-with-mapreduce

•	https://evantamle.wordpress.com/2016/03/14/implement-finding-common-friend-with-map-reduce/

•	https://stackoverflow.com/questions/44310737/hadoop-facebook-mutual-friends-using-mapreduce

## PROBLEM - 2

### Objective

To calculate the average response time. The occurrences of each term is also to be determined in all documents.

### Approach
In the process of calculating the average, mapper will find all the values with same key and performs average operation. In the reducer phase, the sum operation is performed, and parameter count is defined which keeps the count of the iterations. This gives the number of times it is present. In order to find the average, the sum is divided by the total number of items present.

### Workflow

•	MAPPER CLASS - The following snippet shows the mapper class where splitting is done using a delimiter ‘,’. The keys are defined as (doc1,100,$) which are node and response time are defined.


•	REDUCER CLASS - The following snippet shows the reducer class where the grouping of data is performed depending on the previous key value pairs obtained.  


•	MAIN METHOD - The following snippet shows the main method, which combines the mapper and the reducer classes.

### CONFIGURATIONS:

The pom.xml file configuration is as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/xml1.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/1/xml2.JPG?raw=true)

### Evaluation and discussion

In order to find the mutual friends among the friends list, Hadoop map reduce is very helpful and efficient. This is the best way to achieve least network congestion. Summarizing the input values to the reducer results in improving the accuracy of the reducer.

### Contribution

We are a team of two. We divided the work equally but both of us have sound knowledge about the entire assignment as we collaborated throughout the completion of this lab assignment. For the first two Map-Reduce programs, we collaborated and worked on code. 

•	Divya worked on the logic and coding of map function. 

•	Navya worked on reduce function logic and subsequent coding.

### Conclusion

The map reduce implementation of the average response time problem is as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/2/mapreduce%20diagram.JPG?raw=true)

References

•	https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html

•	https://data-flair.training/blogs/hadoop-combiner-tutorial/

•	http://hadooptutorial.info/combiner-in-mapreduce/


## PROBLEM - 3

### Objective

This lab assignment deals with writing and executing interesting and innovative queries in both Hive and Solr. Both simple and complex queries are to be implemented.  Usage of built-in functions as well as complex datatypes such as arrays, structs are required to be used in case of Hive queries. In addition, Complex queries are suggested to be used for Solr queries. 

### Features
Cloudera, A software platform is used for this assignment to run Hive and Solr. It is via the Command line Interface Hive is made use and queries are run on. Solr UI that is provided by Cloudera (In its web browser) is used and data is loaded and eventually queries are executed. One among provided four datasets is used. In this case, We made use of Superheros dataset. Incorporating Complex datatypes such as Arrays, Using built-in functions for Hive and implementing complex and nested queries for Solr queries, This assignment is successfully completed as per the given requirements 

### Dataset

https://www.kaggle.com/claudiodavi/superhero-set/data

### Approach

HIVE

STEP1: Initially, A table has been created with name superheros_1. Complex datatype used here are arrays. The following screenshot depicts the fields within the table as well as syntax used to create table. After the table is created, data from superheros dataset is loaded into the created table using load command.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-1.PNG?raw=true)

STEP2: After the data is loaded into the table, describe command is used to have a look at schema of the table created. Finally, select command is performed to make sure the data is in-fact successfully loaded into the table.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE%20step2.png?raw=true)

**QUERIES**

QUERY1: A wordcount query is performed to count the total number of words in the data that is loaded in the table. Here an in-built function explode is used.

TIME TAKEN: 105.067 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q1.PNG?raw=true)

QUERY2: Query used to identify maximum height of both the genders(male and female)

TIME TAKEN: 29.956 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-2.PNG?raw=true)

QUERY3: This is a pattern matching query where the names of the superheros as well as their eyecolor is displayed whose eyecolor matches with color(pattern) blue

TIME TAKEN: 0.131 seconds

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q3.PNG?raw=true)

QUERY4: A distinct function is used to identify all the unique races from which the superheros belongs to

TIME TAKEN: 73.352 seconds

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q4%20A.PNG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q4%20B.PNG?raw=true)

QUERY5: A query to concatenate both skin color and height of superheros whose height is positive. Results are displayed along with the publisher’s name.

TIME TAKEN: 0.332 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q5.PNG?raw=true)

QUERY6: Query to display the top ten skin colors used by publishers(Marvel and DC comics) for their super heros.

TIME TAKEN: 0.153 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q6.PNG?raw=true)

QUERY7: Query to identify the average weight of female super heros. This is done by grouping the query based on gender.

TIME TAKEN: 68.819 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q7.PNG?raw=true)

QUERY8: In this query, Particular fields of an array datatype race is done. Here race[0] would display the initial content of array.

TIME TAKEN: 0.39 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q8.PNG?raw=true)

TIMETAKEN: 58.044 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/HIVE-Q9.PNG?raw=true)

QUERY10: This query identifies the list of female superheros with no hair whatsoever. There are just two women who are bald and no hair.

TIME TAKEN: 0.506 SECONDS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-1.PNG?raw=true)

**SOLR**

STEP1: Initially, A core is generated and a name is given to it, Followed by the core creation, The schema.xml file is tweaked a little bit and is edited as per the requirements of the fields present in the table. A collection is again created after editing the schema.xml file. The following screenshot depicts the list of commands used for core and collection creation as well as for editing the schema.xml file.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-1.PNG?raw=true)

STEP2: Open the Solr UI and paste the superheros data into the documents space. Since a CSV file is used, Switch the selection from JSON which default to CSV file is. Once the data is successful, A message is displayed on the right-hand side.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-3.PNG?raw=true)

**QUERIES**

QUERY1: This is a query to perform proximity search. Two phrases, “Atom” and “Girl” are considered with a value of 1.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q1.PNG?raw=true)

QUERY2: Query to retrieve all the rows of superheros set whose weight is light (Ranging in between 0 to 70)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q2.PNG?raw=true)

QUERY3: A query to list all the rows with word “Marvel”

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-3.PNG?raw=true)

QUERY4: This is a query in which a Caret symbol is used followed by the boosting factor. The higher the boosting number, The more relevant the retrieved rows are. Here value is 1 is given. The term here is “Red”

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q4.PNG?raw=true)

QUERY5: Display all the heights ranging from exclusive of -10 and inclusive of positive 200.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q5.PNG?raw=true)

**COMPLEX QUERIES**

QUERY6: This query retrieves the data whose publisher is Marvel Comics and female superheros rows.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q6.PNG?raw=true)

QUERY7: Filter is used to identify the humans with good alignment.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q7.PNG?raw=true)


QUERY8: List the rows where the weight is in between -200 and 200 and whose publisher is not “Marvel Comics”

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q8.PNG?raw=true)

QUERY9: List all the rows with eyecolor blue or brown and whose publisher is Marvel Comics.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q9.PNG?raw=true)

QUERY10: Query retrieves rows with skin color blue and “Marvel Comics” Publisher. It excludes all those rows with empty skin_color fields. (-- indicates that).

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-Q10.PNG?raw=true)

### Configurations:

For the purpose of loading the data into Solr UI, Changes to Schema.xml file was needed to be done. The following screenshot depicts the changes that have been made to the file. All the fields such as skin color, Race, Publisher etc. are included into it. Also, Duplicate fields such as id is removed.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/Lab/documentation/3/SOLR-2.PNG?raw=true)

### Evaluation and discussion

Efficient queries which consumes minimal time are written and successfully executed in both Solr and Hive. These queries when executed retrieves useful information.

### Contribution

For Hive and Solr Queries. Both of us wrote and executed five queries each. As a result, both of us have an experience of working together on both Hive and Solr. Each query was initially discussed among them and then we proceeded with implementation. For making a lab assignment report, Navya worked on Hive and the other teammate Divya worked on Solr. 
•	Map-Reduce diagrams were drawn online by Divya. 
•	The step by step process is illustrated by Navya. 

### Conclusion

Execution is done as per the given requirements and conditions. 

### References

1.	https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html

2.	https://www.edureka.co/blog/hive-commands-with-examples












































