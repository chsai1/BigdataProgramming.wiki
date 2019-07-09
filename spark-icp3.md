## PROBLEM STATEMENT:

1.  To perform following executions on given dataset

     1.  Import the dataset and create data frames directly on import. 

     2.  Save data to file.

     3.  Check for Duplicate records in the dataset.

     4.  Apply Union operation on the dataset and order the output by CountryName alphabetically. 

     5.  Use Groupby Query based on treatment.

2.  To perform following additional tasks on the dataset

     1.  Apply the basic queries related to Joins and aggregate functions (at least 2)

     2.  Write a query to fetch 13th Row in the dataset. 

## TOOLS USED:

  To proceed with this icp, tools used are Intellij IDE(Scala).


## CONFIGURATIONS:

The following snippet shows the configurations defined for this icp.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/build%20file.JPG?raw=true)

## Question 1 approach:

1. To import the given dataset and create the data frames. This can be seen in the following snippet.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20importing%20dataset%20and%20creating%20data%20frames.JPG?raw=true)

2. The following snippet shows the code for saving the file into a text file.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20save%20file.JPG?raw=true)

4. The following snippet shows the union operation on the dataset along with ordering of output by CountryName alphabetically.

Here, the column number of '13' is chosen which has either YES or NO. Initially, the entire table is selected and the condition 'C13 is YES' and 'C13 is NO' are checked which is then ordered by the countryname, whose column number is '3'.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20union.JPG?raw=true)

The following snippet shows the corresponding output of UNION OPERATION.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/union%20output.JPG?raw=true)

5.  The following snippet shows the Groupby Query based on treatment.

Here, the treatment column is considered as 'C7'. Initially the column C7 is selected from the table with a count and groupby treatment is performed.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20groupby.JPG?raw=true)

The following snippet shows the corresponding output of GROUPBY OPERATION.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/groupby%20output.JPG?raw=true)








