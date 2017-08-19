# CATRACA Architecture 

CATRACA has a 3 layer architecture:
<p align="center">
  <img src="https://github.com/tinchoa/catraca/blob/master/images/architecture.png">
</p>


The first module, **the capture module**, is responsible for capturing the packets. The packets are captured, through traffic mirroring, by the [_libpcap_](http://www.tcpdump.org/) library. A python application based on [_flowtbag_](https://dan.arndt.ca/projects/flowtbag/) abstracts the packages into streams. A flow is defined as a sequence of packets with the same quintuple source IP, destination IP, source port, destination port, and protocol, during a time window. In all, 46 flow features are extracted and published in a producer/consumer service of [_Apache Kafka_](https://kafka.apache.org). This service operates as a low latency queue and data flow manipulation system, where queue features are consumed by the processing module.

**The processing module**, is instantiated in a dedicated cloud for sorting and has a core processing core, [_Apache Spark_](https://spark.apache.org). The Spark framework has been chosen among the different flow-processing platforms because it has the best fault tolerance performance[1](http://ieeexplore.ieee.org/abstract/document/7841533/),  making CATRACA more robust in case of failure. Spark is implemented in a machine cluster following the master/slave model, where slaves have the capacity to expand and reduce resources, making the system scalable. Once the flow arrive in the processing module, the feature selection algorithm[2](https://www.gta.ufrj.br/ftp/gta/TechReports/ALM17.pdf) selects the most important characteristics for threat classification.
In the processing step, the processed metadata is enriched through different information such as the geographical location of the analysed IPs. Finally, the flows are classified as malicious or benign through machine learning algorithms (ML) based on decision trees.

Finally, the **visualization module** is implemented using the [_Elastic Stack_](https://www.elastic.co/). The elastic stack allows custom event viewing in real time. Thus, the output of the processing module is sent to the [_elasticsearch_](https://www.elastic.co/products/elasticsearch) which provides a fast search and store service. Elasticsearch communicates through queries with the user interface that runs in the [_Kibana_](https://www.elastic.co/products/kibana) environment in which represents the results to be viewed by the user.


# CATRACA Topology

The topology used in CATRACA is the in Figure
![Figure 2](https://github.com/tinchoa/catraca/blob/master/images/topology.png)

To access via ssh protocol:
* Kafka01: 10.10.10.7
* Kafka02: 10.10.10.3

* master: 10.10.10.6
* slave01: 10.10.10.9
* slave02: 10.10.10.13
* slave03: 10.10.10.11

* elastic01: 10.10.10.15
* kibana01: 10.10.10.10

# Installation

In order to install:
* Apache Kafka, please follow this tutorial [Kafka Installation ](https://devops.profitbricks.com/tutorials/install-and-configure-apache-kafka-on-ubuntu-1604-1/)

* Apache Spark [Spark Installation](http://data-flair.training/blogs/install-apache-spark-multi-node-cluster/) 

* Hadoop [Hadoop Installation](http://pingax.com/install-apache-hadoop-ubuntu-cluster-setup/)

* ElasticStack (ElasticSearch, Logstash, Kibana) [ElasticStack Installation](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elk-stack-on-ubuntu-14-04) 


