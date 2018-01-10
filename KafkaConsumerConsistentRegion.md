_The current design page does not describe what happens with the operator in a consistent region so using this page as notes to try and understand it._

## Overview

The operator has two threads, related to two queues.

* `processThread` started by `AbstractKafkaConsumerOperator.allPortsReady()` that calls the method `produceTuples()`. This pulls messages of the blocking queue `messageQueue` and submits them as tuples.
* `eventThread` started by `KafkaConsumerClient` that pulls events off `eventQueue` and processes them. Events are added by:
   * `StateHandler` processing 
   * Control tuples on the optional input port
   * `AbstractKafkaConsumerOperator.shutdown()`

Events are used to start the `KafkaConsumerClient` polling (fetching messages) which are added to the `messageQueue`. While the `KafkaConsumerClient` is polling messages are added to `messageQueue` **regardless** of what the operator is doing, specifically messages are being read from Kafka:
   * before all ports ready
   * while any operator consistent region state processing is occurring (rest, checkpoint, drain etc.)

`messageQueue` is bounded to `100*max_poll_size`, thus if each poll can return 500 messages (the default) then `messageQueue` can contain 50,000 messages (instances of `ConsumerRecord`).

## Initialization

## ProduceTuples
Potential issues:
 * [Line 468](https://github.com/IBMStreams/streamsx.kafka/blob/develop/com.ibm.streamsx.kafka/impl/java/src/com/ibm/streamsx/kafka/operators/AbstractKafkaConsumerOperator.java#L468) - Permit is acquired in the try block that releases it, this is not standard practice.
 *
