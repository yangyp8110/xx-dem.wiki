## 安装
* [Mysql主从](https://github.com/yangyp8110/xx-dem/wiki/MySQL-%E4%B8%BB%E4%BB%8E)
* [Zookeeper集群](https://github.com/yangyp8110/xx-dem/wiki/zookeeper%E5%8D%95%E6%9C%BA%E4%BC%AA%E9%9B%86%E7%BE%A4)
* [canal](https://github.com/yangyp8110/xx-dem/wiki/HA%E9%85%8D%E7%BD%AE)
* [kafka](https://github.com/yangyp8110/xx-dem/wiki/kafka)
## 环境
* 启动mysql主从
* 启动zookeeper
* 启动canal
* 启动kafka
## kafka客户端
* 参考Api：[Apache kafka Api](http://kafka.apache.org/documentation/#producerapi)
* 示例操作，以person表为topic，存入kafka实体person的json串。(后面从kafka消费时，按person来反序列化即可)
  * [KafkaProducer 源码示例](http://kafka.apache.org/0110/javadoc/index.html?org/apache/kafka/clients/producer/KafkaProducer.html)
  * [KafkaConsumer 源码示例](http://kafka.apache.org/0110/javadoc/index.html?org/apache/kafka/clients/consumer/KafkaConsumer.html)
## 客户端查看
* topic `test-person` 发布成功 
```
[root@localhost kafka_2.11-0.11.0.0]# bin/kafka-topics.sh --list --zookeeper 192.168.74.129:2181
test
test-person
testTopic
[root@localhost kafka_2.11-0.11.0.0]# 
```