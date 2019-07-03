## PROBLEM STATEMENT:

1.  To write a spark program with two Spark Transformations and two Spark Actions. 

2.  To perform secondary sorting on any input.

3.  (BONUS) To count the frequency of characters by implementing the character count in the given input with MapReduce algorithm

## TOOLS USED:

         To proceed with this icp, tools used are Intellij IDE(Scala).

## CONFIGURATIONS:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/build%20file.JPG?raw=true)

## Question 1 approach:

In this problem, the two transformations used are flatmap and map and the two actions used are foreach and take. Here, the operations performed are wordcount. 


The following is the input text file considered for this. 


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/1%20and%20bonus%20input.JPG?raw=true)


The following is the code considered for this.

Here, an input text file is given as input. As per the given regular expression, the words are split according to the given condition. 


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/wordcount%20code.JPG?raw=true)

The following is the output obtained for this.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/wordcount%20output.JPG?raw=true)

## Question 2 approach:

The following snippet shows the input file considered for this.


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/secondary%20sort%20input.JPG?raw=true)

The following snippet shows the code for secondary sort.

Secondary sorting is a sorting where values are sorted along with keys. Here, usaual mapreduce is performed along with partitioning and sorting of data. 


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/secondary%20sort%20code.JPG?raw=true)

The following snippet shows the output for secondary sort.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/secondary%20sort%20output1.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/secondary%20sort%20output2.JPG?raw=true)


## BONUS QUESTION:

Here, in the character count, the split condition is given as blank which takes it as character count.

The following snippet shows the input file for the character count.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/1%20and%20bonus%20input.JPG?raw=true)

The following snippet shows the code file for the character count. From the snippet below, you can see that initially, data is grouped based on composite key. The composite key is name of the fruit. Once after the grouping is done, sorting is executed.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/bonus%20code.JPG?raw=true)

The following snippet shows the output file for the character count.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP1/documentation/bonus%20output.JPG?raw=true)

## REFERENCES:

1. https://spark.apache.org/examples.html

2. http://codingjunkie.net/spark-secondary-sort/

3. http://timepasstechies.com/spark-secondary-sorting-example-using-rdd-dataframe/










