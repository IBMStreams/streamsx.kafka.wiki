# Operator Design Documents

 * [KafkaConsumer](https://github.com/IBMStreams/streamsx.kafka/wiki/%5BDRAFT%5D-KafkaConsumer-Operator-Design)
 * [KafkaProducer](https://github.com/IBMStreams/streamsx.kafka/wiki/%5BDRAFT%5D-KafkaProducer-Operator-Design)

# Schedule and Roadmap

| Toolkit Version | Supported Kafka Version | Release Date | Status |
| --- | --- | --- | --- |
| v1.0.0 | v0.10.x | End of June 2017 | Released |
| v1.1.0 | v0.10.x | End of July 2017 | Released |
| v1.2.0 | v0.10.x | Fall 2017 | Unreleased |
| v1.3.0 | v0.11.x | Fall 2017 | Unreleased |
| TBD | v1.x | TBD | Unreleased |

### v1.0.0 (End of June 2017)
 * Initial release of Kafka toolkit
 * Support for Kafka v0.10.x
 * Support for *at least once* message semantic

### v1.1.0 (End of July 2017)
 * Add a parameter to allow users to dynamically set the client ID

### v1.3.0 (Fall 2017)
 * Support for Kafka v0.11.x
 * Implement Kafka's exactly once and transactional messaging API ( [KIP-98](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging) )

### vNext (???)
 * Support for Kafka v1.x
 * !! Kafka v1.x release date not yet available !!