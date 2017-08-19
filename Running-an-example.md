# Offline  Classification

connect Spark Master:

`ssh -i cloud-martin.pem ubuntu@10.10.10.6`

upload the dataset to hdfs:

`hdfs dfs -put dataset.csv /user/app`

from $SPARK_HOME 

`bin/spark-submit --master spark://master:7077 new-offline.py  hdfs://master:9000/user/app/dataset.csv`

This example could be also executed in pyspark shell

`pyspark --master spark://master:7077 `

in this interactive shell, we need to copy and paste the code, we suggest the use of `%cpaste` to paste without any indentation.

The results will be displayed on the screen:
> Summary Stats
> Acuracy = 0.990038032436
> Test Error = 0.00996196756424
> Precision = 0.990038032436
> Recall = 0.990038032436
> F1 Score = 0.990038032436

In addition, results are stored in hdfs as following:
>hdfs://master:9000/user/app/Results_<inputfile>

that can be retrieved:

`hdfs dfs -getmerge hdfs://master:9000/user/app/Results_<inputfile> /tmp/Results.txt`

# Online classification + Visualization

connect Spark Master:

`ssh -i cloud-martin.pem ubuntu@10.10.10.6`

from $SPARK_HOME 

`spark-submit --master spark://master:7077 --packages <package elasticSearch> --jars <connector elastic search>,<connector kakfa> <python code> hdfs://master:9000/user/app/dataset <kafka cluster> <kafka topic> `

* package elasticSearch: TargetHolding:pyspark-elastic:0.4.2
* connector elastic search: /opt/spark/jars/elasticsearch-spark-20_2.10-5.5.1.jar
* connector kafka: /opt/spark/jars/spark-streaming-kafka-0-8-assembly_2.11-2.1.1.jar
* python code:  [[detection-with-elastic.py|https://github.com/tinchoa/catraca/blob/master/processing-module/detection-with-elastic.py]] 
