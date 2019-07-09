## PROBLEM STATEMENT:

PART-1.  To perform following executions on given dataset

    1.  Import the dataset and create data frames directly on import. 

    2.  Save data to file.

    3.  Check for Duplicate records in the dataset.

    4.  Apply Union operation on the dataset and order the output by CountryName alphabetically. 

    5.  Use Groupby Query based on treatment.

PART-2.  To perform following additional tasks on the dataset

    1.  Apply the basic queries related to Joins and aggregate functions (at least 2)

    2.  Write a query to fetch 13th Row in the dataset. 

## TOOLS USED:

  To proceed with this icp, tools used are Intellij IDE(Scala).


## CONFIGURATIONS:

The following snippet shows the configurations defined for this icp.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/build%20file.JPG?raw=true)

## PART 1 approach:

1. To import the given dataset and create the data frames. This can be seen in the following snippet.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20importing%20dataset%20and%20creating%20data%20frames.JPG?raw=true)

2. The following snippet shows the code for saving the file into a text file.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20save%20file.JPG?raw=true)

3. The following snippet shows the code for finding the duplicate.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20duplicate.JPG?raw=true)

The following snippet shows the output of the duplicate operation

As there are no duplicates, there will be an empty list.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/duplicate%20output.JPG?raw=true)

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


## PART-2 approach

1a) To perform join operation on the given dataset. 

      Here, in order to perform join operation, we need two sets of data. So, the same data is loaded twice. S1 and S2 are two sets of data. 

      Join operation is performed based on the common column data. So for this, the column C3 from S1 and C4 from s2 are selected and the join operation is performed based on the condition ' s1.C3 = s2.C3'.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20join.JPG?raw=true)

The following snippet shows the corresponding output of JOIN OPERATION.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/join%20output1.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/join%20output2.JPG?raw=true)

1b)  To perform aggregation functions on the given dataset. 

       Aggregation functions are nothing but SUM, COUNT, MIN, MAX,AVG. Here, I have done SUM and COUNT functions on the fiven dataset.  

       The following snippet shows the code for the aggregation functions on column C1 i.e age.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%20aggregation%20sum%20and%20count.JPG?raw=true)

       The following snippet shows the corresponding output of AGGREGATION FUNCTION - 'COUNT'.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/aggregation%20count%20output.JPG?raw=true)

       The following snippet shows the corresponding output of AGGREGATION FUNCTION - 'SUM'.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/aggregation%20sum%20output.JPG?raw=true)


2)  To perform a query to fetch 13th Row in the dataset, 'take' is used which acts like the limit.

        The following snippet shows the code for this.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/CODE%2013th%20row%20of%20dataset.JPG?raw=true)


        The following snippet shows the output of the 13th row
![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP3/documentation/13th%20row%20of%20dataset.JPG?raw=true) 


## REFERENCES

* http://allaboutscala.com/big-data/spark/

* https://stackoverflow.com/questions/43232363/get-min-and-max-from-a-specific-column-scala-spark-dataframe

* https://www.dofactory.com/sql/select-count-sum-avg














