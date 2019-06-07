### PROBLEM STATEMENT 

1. Counting the frequency of words in the given input with MapReduce algorithm. 

2. Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm. (BONUS POINT) 

3. Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm.

### TOOLS USED
* To proceed with this icp, tools used are Intellij IDE(Maven), Cloudera, Virtual Box, Java.
* In the bonus question, it includes counting each and every character in the given input file.

### CONFIGURATIONS
            The xml file is as follows.


<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>gid</groupId>
    <artifactId>aid</artifactId>
    <version>1.0-SNAPSHOT</version>

    <repositories>
        <repository>
            <id>apache</id>
            <url>http://maven.apache.org</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>org.apache.hadoop</groupId>
            <artifactId>hadoop-core</artifactId>
            <version>1.2.1</version>
        </dependency>
        <dependency>
            <groupId>org.apache.hadoop</groupId>
            <artifactId>hadoop-common</artifactId>
            <version>3.2.0</version>
        </dependency>
    </dependencies>

</project>

### Question 1 approach:

Here, word count problem is applied on an input file with some text content. The mapper phase tokenizes the string into set of tokens and assigns a value of 1 and is passed to reduce phase. In the reducer phase, aggregation is done and the output of word count is displayed 

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp2/documentation/output-1.JPG?raw=true)

### Question 2 approach:

In this program, an even number is found out by dividing it with '2'. If the remainder is 0, It is categorized as an even number . Remaining are odd numbers. In Mapper phase, Numbers are divided into 'even' and 'odd' category. In Reduce phase, aggregation of these numbers are done and the total count of even and odd numbers are displayed.


![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp2/documentation/output-2.JPG?raw=true)

### Question 3 approach:

Here charecterwise splitting is done.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp2/documentation/output-3.JPG?raw=true)


### REFERENCES

* https://dzone.com/articles/word-count-hello-word-program-in-mapreduce
* https://github.com/arundhaj/mapreduce/blob/master/src/main/java/com/arundhaj/mapreduce/EvenOdd.java


