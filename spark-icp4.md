## PROBLEM STATEMENT:

1. To create a Spark Streaming using Log File Generator.

2. To perform Spark Streaming for TCP Socket - To write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

## TOOLS USED:

To proceed with this icp, tools used are Pycharm(Pyspark).

## QUESTION 1 approach:

In order to create a spark streaming, a file.py is used which is used to generate log files. Here, lorem.txt is loaded for which the log files are generated. The text is loaded from this text file.

The following screenshots show the code and output of the file.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/CODE%20file.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/log%20file%20generation%20output.JPG?raw=true)

For the streaming, there is another file where streaming of the text from the given file is done. This shows the number of words in a file which is managed by count.

The following snippets show the code and output of the streaming execution.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/CODE%20streaming.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/log%20file%20generator.JPG?raw=true)

## QUESTION 2 approach:

Here, the word count operation is performed under a respective host. The command 'ns -l -p port number' is used in order to execute the wordcount under a localhost using netcat. Here, usual wordcount operation is done - like initially, splitting is done followed by map and reduce oprations.

The following snippet shows the code and input text given in the localhost using command prompt.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/CODE%20wordcount.JPG?raw=true)

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/wordcount%20input%20in%20cmd.JPG?raw=true)

The following snippet shows the output that is obtained while the execution of the streamer and the netcat command with port number are simultaneously done.

![](https://github.com/saidivyachennupati/BigdataProgramming/blob/master/Spark/ICP4/documentation/wordcount%20output.JPG?raw=true)


## REFERENCES

* http://geoinsyssoft.com/pyspark-wordcount-program/

* https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

* https://www.edureka.co/blog/spark-streaming/