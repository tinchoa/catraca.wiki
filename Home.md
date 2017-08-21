# CATRACA Architecture 

The CATRACA architecture is composed of three layers: Visualization Layer, Processing Layer and Capture Layer 

<p align="center">
  <img src="https://github.com/tinchoa/catraca/blob/master/images/architecture.png">
</p>


The first layer, **the capture layer**, is responsible for capturing the packets. The packets are captured, through traffic mirroring, by the [_libpcap_](http://www.tcpdump.org/) library. A python application based on [_flowtbag_](https://dan.arndt.ca/projects/flowtbag/) abstracts the packages into streams. A flow is defined as a sequence of packets with the same quintuple source IP, destination IP, source port, destination port, and protocol, during a time window. In all, 46 flow features are extracted and published in a producer/consumer service of [_Apache Kafka_](https://kafka.apache.org). This service operates as a low latency queue and data flow manipulation system, where queue features are consumed by the processing layer.

**The processing layer**, is instantiated in a dedicated cloud for sorting and has a core processing core, [_Apache Spark_](https://spark.apache.org). The Spark framework has been chosen among the different flow-processing platforms because it has the best fault tolerance performance [1](http://ieeexplore.ieee.org/abstract/document/7841533/),  making CATRACA more robust in case of failure. Spark is implemented in a machine cluster following the master/slave model, where slaves have the capacity to expand and reduce resources, making the system scalable. Once the flow arrive in the processing layer, the feature selection algorithm [2](https://www.gta.ufrj.br/ftp/gta/TechReports/ALM17.pdf) selects the most important characteristics for threat classification.
In the processing step, the processed metadata is enriched through different information such as the geographical location of the analyzed IPs. Finally, the flows are classified as malicious or benign through machine learning (ML) algorithms based on decision trees.

Finally, the **visualization layer** is implemented using the [_Elastic Stack_](https://www.elastic.co/). The elastic stack allows custom event viewing in real time. Thus, the output of the processing layer is sent to the [_elasticsearch_](https://www.elastic.co/products/elasticsearch) which provides a fast search and store service. Elasticsearch communicates through queries with the user interface that runs in the [_Kibana_](https://www.elastic.co/products/kibana) environment in which represents the results to be viewed by the user.
