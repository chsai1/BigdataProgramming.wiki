## PROBLEM STATEMENT:

To perform following operations on the given dataset

1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2. Triangle Count

3. Find Shortest Paths w.r.t. Landmarks

4. Apply Page Rank algorithm on the dataset.

5. Save graphs generated to a file.

## TOOLS USED:

To proceed with this icp, tools used are IntelliJ(Scala).

## QUESTION 1 approach:

The following snippet shows the importing of dataset and creating the dataframes and generating graphs out of it. The corresponding vertices and edges are resulted as output.

The dataset 'Stations' is considered as vertices of the graph and 'Trips' dataset is considered as the edges of the graph. 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/1%20importing%20dataset.JPG?raw=true)


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/1%20creating%20graph.JPG?raw=true)

The following snippet shows the output of creating a graph

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%201%20edges%20of%20a%20graph.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%201%20vertices%20of%20a%20graph.JPG?raw=true)


## QUESTION 2 approach:

The following snippet shows the code for triangle count. This is nothing but the number of triangles that could be formed using each node of the graph. This comprises of 3 nodes in the graph. 

This is achieved using a count variable and the pre-defined function 'trianglecount'

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/2%20triangle%20count.JPG?raw=true)

The following snippet shows the output of triangle count considering each node in the graph.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%202%20triangle%20count.JPG?raw=true)

## QUESTION 3 approach:

The following snippet shows the code for the shortest path considering all the landmarks. 

To achieve this, a pre-defined function 'shortestpath.landmarks' is used.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/3%20shortestpath.JPG?raw=true)

The following snippet shows the output for the shortest path.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%203%20shortest%20path.JPG?raw=true)

## QUESTION 4 approach:

The following snippet shows the code for the pagerank. Here, the pagerank for the vertices and the edges is shown. To achieve this, a pre-defined function 'pageRank.resetProbability' is used.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/4%20pagerank.JPG?raw=true)

The following snippet shows the output of the pagerank.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%204%20pagerank.JPG?raw=true)

## QUESTION 5 approach:

The following snippet shows the code for the saving the output to a file. 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/5%20save%20to%20a%20file.JPG?raw=true)

The following snippet shows the ouput of the saved files.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%205%20save%20output%20to%20file.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%205a%20save%20output%20to%20file.JPG?raw=true)

## BONUS:

* To apply BFS algorithm on the graph.

It is a searching mechanism between all the nodes in the graph. It consists of roots and neighbors. The main point is to search a particular element among the entire graph.

The following snippet shows the code for the BFS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/Bonus%20BFS.JPG?raw=true)

The following snippet shows the output of BFS.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP6/documentation/output%20BFS.JPG?raw=true)
  

## REFERENCES:

* https://databricks.com/blog/2016/03/03/introducing-graphframes.html

* https://spark.apache.org/docs/latest/graphx-programming-guide.html

* https://github.com/apache/spark/blob/master/graphx/src/main/scala/org/apache/spark/graphx/lib/PageRank.scala




