## PROBLEM STATEMENT:

1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2. Concatenate chunks into list & convert to DataFrame

3. Remove duplicates

4. Name Columns

5. Output DataFrame

6. Create vertices

7. Show some vertices

8. Show some edges

9. Vertex in-Degree

10. Vertex out-Degree

11. Apply the motif findings.

## TOOLS USED:

To proceed with this icp, tools used are IntelliJ(Scala).

## QUESTION 1 approach:

The following snippet shows the importing of dataset and creating the dataframes and generating graphs out of it.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/Import%20the%20dataset%20as%20a%20csv%20file%20and%20create%20data%20frames%20directly%20on%20import%20create%20graph.JPG?raw=true)

## QUESTION 2, 3, 4, 6 approach:

The following snippet shows the concatenate operation (concatenation of two columns named - lat,lan from the dataframe named 'Stations').

It also shows the renaming of edges and vertices by using the command 'withColumRenamed' and checking of duplicates by using 'distinct' command from the imported datasets or graphs. It also has the creation of graph from these vertices and edges.


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/concatenation,duplicates,renaming%20and%20creating%20edges%20and%20creating%20graph.JPG?raw=true)
Concatenate chunks into list & convert to DataFrame

The following snippet shows the output of concatenate operation 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20concatenation.JPG?raw=true)

## QUESTION 5 approach:

The following snippet shows the output dataframe created.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/output%20dataframe.JPG?raw=true)

The following snippet shows the output dataframes.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20datframe%201.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20datframe%202.JPG?raw=true)

## QUESTION 7,8,9,10 approach:

The following snippet shows the piece of code for 

     Q-7:  showing vertices - '.show()' function is used
    
     Q-8: showing edges -  '.show()' function is used

     Q-9: vertex in-degree - Here, a predefined function InDegree is used along with orderby function. 

     Q-10: vertex out-degree - Here, a predefined function OutDegree is used along with orderby function. 


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/showing%20vertices%20and%20edges,indegree,outdegree.JPG?raw=true)


The output for showing vertices is as follows

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20vertices%20showing.JPG?raw=true)


The output for showing edges is as follows

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20edges%20showing.JPG?raw=true)

The output for vertex indegree is as follows

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20indegree.JPG?raw=true)

The output for vertex outdegree is as follows

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20outdegree.JPG?raw=true)

## QUESTION 11 approach:

The following snippet shows the motif findings (this is nothing but finding the sub-graphs which can be traversed in either ways.). Here, the pattern considered is 'a to b' and 'b to a'.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/applying%20motifs.JPG?raw=true)

The following snippet shows the output of motif findings

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20motifs.JPG?raw=true)

## BONUS approach:

1. Vertex degree - The following snippet shows the finding of degree with respect to a particular vertex. This is done with help of union operation. 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/BONUS-vertex%20degree.JPG?raw=true)

The following snippet shows the output of vertex degree

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20vertex%20degree.JPG?raw=true)

2. Most common destinations in the dataset - The following snppet shows the common destinations which is implemented using groupby operation. Here limit 3 is used to show the top 3 of the destinations.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/most%20common%20destinations%20in%20the%20dataset.JPG?raw=true)

The following snippet shows the output of most common destination.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20most%20common%20destinations%20in%20the%20dataset.JPG?raw=true)

3. The station with the highest in degrees but fewest out degrees - The following snippet shows the code for getting the station that has more indegree but less outdegree value using join operation where i and j are the files created for storing the output as a file.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/highest%20ratio%20of%20in%20degrees%20but%20fewest%20out%20degrees.JPG?raw=true)

The following snippet shows the output of the more indegree but less outdegree value


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP5/documentation/OUT%20high%20indegree%20less%20outdegree.JPG?raw=true)

## REFERENCES:

* https://www.datascience.com/blog/graph-computations-apache-spark

* https://spark.apache.org/docs/latest/graphx-programming-guide.html

* https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html














