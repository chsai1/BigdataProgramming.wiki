## PROBLEM STATEMENT:

1.  To perform merge sort for the given array of input. Here, the given array should be divided into two sub-arrays and combined into one for sorting. Use mapreduce for solving this.

2.  To implement Breadth First Search in Graph using MapReduce algorithm.

## TOOLS USED:

 To proceed with this icp, tools used are Intellij IDE(Scala).

## CONFIGURATIONS:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/build%20file.JPG?raw=true)


## Question 1 approach:

*  Merge sort operation is performed using mapreduce algorithm. Firstly, the given input array is divided into two sub-arrays and merged after sorting is performed. 


*  To solve this, there are two functions that are executed. They are merge() and mergesort(). Based on the midvalue, splitting of array is done using mergesort() method. Multiple number of splitted arrays are merged using the merge() method. 

*  Here, an array is considered as an input. This input array is then parellelised, followed by the defined functions.

*  Firstly, a midpoint is found by dividing the first and last value numbers by 2. After division, merge() function is called for the sizes of each sub-array is found. Then two splits of left and right arrays are created. The element which is less in one array than the other one will be the element that will be put in the merged array.


The following snippet shows the code for merge sort.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20code%201.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20code%202.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20code%203.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20code%204.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20code%205.JPG?raw=true)

The following snippet shows the output of merge sort

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/merge%20output.JPG?raw=true)


## Question 2 approach:

* BFS is nothing but avoiding the visited node where in the already visited node is marked. A graph is given in the form of lists. A function BFS is defined with several parameters - starting vertex as well as the entire graph.

*  BFS0 is defined with elements of each list as well a visited list containing the vertices that are already visited.

*  FilterNot() function is used to unfilter all the visited nodes. If the adjacent space is empty, it assumes it to be already visited node.

The following snippet shows the code for BFS.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/bfs%20code%201.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/bfs%20code%202.JPG?raw=true)

The following snippet shows the output for BFS

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP2/documentation/bfs%20output.JPG?raw=true)

## REFERENCES

*  https://gist.github.com/fancellu/5e00336840098c194551

*  https://dzone.com/articles/how-could-scala-do-merge-sort

*  https://stackoverflow.com/questions/41347337/how-to-implement-breadth-first-search-in-scala-with-fp

*  https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala







