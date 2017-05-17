The MessageHubConsumer operator is a wrapper around the KafkaConsumer operator. The goal of this operator is to make it was easy as possible to connect to MessageHub and consume messages from a topic. 

To make connectivity as simple as possible, this operator provides the following functionality: 

 * Sets a default value for the **appConfigName** parameter to `messagehub`. Users can specify connectivity properties (i.e. bootstrap.servers, sasl.jaas.config, etc) in an application configuration named `messagehub` and the operator will automatically read those properties without the user needing to specify a value the **appConfigName** parameter. 
 * In addition to setting a default value for the **appConfigName** parameter, the operator will look for a special property named `messagehub.creds` in the application configuration. Users can store the entire MessageHub credentials JSON in this property. The operator will parse the JSON and automatically configure all of the necessary properties in order to connect to MessageHub. 
 * A new parameter called **messageHubCredsFile** will be provided to allow the user to store the MessageHub credentials JSON in a file rather than in an application configuration. This parameter is useful for users who want to test and debug their applications while running in standalone mode.

For information on what this operator supports, see the [KafkaConsumer Operator Design ](https://github.com/IBMStreams/streamsx.kafka/wiki/%5BDRAFT%5D-KafkaConsumer-Operator-Design)

### Parameters

| Parameter Name | Default | Description |
| --- | --- | --- |
| messageHubCredsFile | | Specifies the name of the file that contains the entire MessageHub credentials JSON. |