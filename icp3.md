### Problem statement:

Create a Map-Reduce Program to perform the task of matrix multiplication.

### Features:

* To proceed with this icp, tools used are Intellij IDE(Maven), Cloudera, Virtual Box, Java.
* In the bonus question, it includes counting each and every character in the given input file.

### Configuration:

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

### Approach:

The input files are as below.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp3/documentation/input%20m.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp3/documentation/input%20n.JPG?raw=true)

Here, matrix multiplication is done. There are two phases- mapper and reduce phases. Mapper phase is used to generate key value pairs. There are fed as input to reduce phase. In the reduce phase, aggregation is done and matrix multiplication is performed.

The output of the considered inputs is as follows:

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Hadoop/ICP/hadoopicp3/documentation/output.JPG?raw=true)

### References:

* https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
* https://stackoverflow.com/questions/9708427/hadoop-matrix-multiplication