# Offline  Classification

connect Spark Master:

`ssh -i cloud-martin.pem ubuntu@10.10.10.6`

upload the dataset to hdfs:

`hdfs dfs -put dataset.csv /user/app`

from $SPARK_HOME 

`bin/spark-submit --master spark://master:7077 new-offline.py  hdfs://master:9000/user/app/dataset.csv`

This example could be also executed in pyspark shell

` pyspark --master spark://master:7077 ``

in this interactive shell, we need to copy and paste the code, we suggest the use of `%cpaste` to paste without any indentation.
