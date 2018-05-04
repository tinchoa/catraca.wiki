# Offline  Classification

Connect Spark Master (`10.10.10.6`):

    ssh -i cloud.pem ubuntu@10.10.10.6

Upload your dataset file to hdfs:

    hdfs dfs -put dataset.csv /user/app

From `$SPARK_HOME` (`/opt/spark`)

    bin/spark-submit --master spark://master:7077 <python script>  hdfs://master:9000/user/app/dataset.csv

* \<python script\>:  [[new-offline.py|https://github.com/tinchoa/catraca/blob/master/processing-layer/new-offline.py]] 

This example could be also executed in pyspark shell

    pyspark --master spark://master:7077

In this interactive shell, we need to copy and paste the code, we suggest the use of `%cpaste` to paste without any indentation.

The results will be displayed on the screen:

    Summary Stats
    Accuracy = 0.990038032436
    Test Error = 0.00996196756424
    Precision = 0.990038032436
    Recall = 0.990038032436
    F1 Score = 0.990038032436

In addition, results are stored in hdfs as following:

    hdfs://master:9000/user/app/Results_<inputfile>

That can be retrieved with:

    hdfs dfs -getmerge hdfs://master:9000/user/app/Results_<inputfile> /tmp/Results.txt

# Online Classification + Visualization

In the virtual machine, we would like to capture the packets execute:

    python read_network.py <kafka topic> <kafka-server>

Where

* \<kafka server\>: 10.10.10.3
* \<kafka topic\>: spark

Connect to the Spark Master:

    ssh -i cloud-martin.pem ubuntu@10.10.10.6

upload the features description [file](https://github.com/tinchoa/catraca/blob/master/processing-layer/features-des.txt) to HDFS:

     hdfs dfs -put features-des.txt /user/app


From `$SPARK_HOME` (`/opt/spark`)

    spark-submit --master spark://master:7077 --packages <package elasticSearch> --jars <connector elastic search>,<connector kakfa> <python code> hdfs://master:9000/user/app/dataset <kafka server> <kafka topic>

* \<package elasticSearch\>: TargetHolding:pyspark-elastic:0.4.2
* \<connector elastic search\>: /opt/spark/jars/elasticsearch-spark-20_2.10-5.5.1.jar
* \<connector kafka\>: /opt/spark/jars/spark-streaming-kafka-0-8-assembly_2.11-2.1.1.jar
* \<python code\>:  [[detection-with-elastic.py|https://github.com/tinchoa/catraca/blob/master/processing-module/detection-with-elastic.py]] 
* \<kafka server\>: kafka01:2181
* \<kafka topic\>: spark

to visualize the data access the [Kibana Dashboard](http://10.240.180.30:5601/app/kibana#/dashboard/a6857100-81bb-11e7-a3a3-83f0daea6dc2?_g=(refreshInterval%3A('%24%24hashKey'%3A'object%3A1709'%2Cdisplay%3A'1%20minute'%2Cpause%3A!f%2Csection%3A2%2Cvalue%3A60000)%2Ctime%3A(from%3A'2017-08-16T06%3A07%3A13.829Z'%2Cinterval%3A'1m'%2Cmode%3Aabsolute%2Ctimezone%3AEurope%2FBerlin%2Cto%3A'2017-08-16T10%3A49%3A28.856Z')))



![dashboard example](https://github.com/tinchoa/catraca/blob/master/images/screen.png)

To consume logs from and IDS (Suricata) run:
    /usr/share/logstash/bin/logstash -f /etc/logstash/kafka.conf

 [[kafka.conf|https://github.com/tinchoa/catraca/blob/master/capture-module/logstash/kafka.conf]], this will automatically read the folder defined in the path and produce messages for kafka.
