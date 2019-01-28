# Configurations
The configurations are loaded by a json file. An example of configuration can be found here: `test/configs/generic.json`

The fields are the followings:

| Field | Optional | type | Description |
| --- | --- | --- | --- |
| `blockchain` | no | *string* | The name of the blockchain |
| `organization` | no | *string* | The organization to which the peer belongs |
| `role` | no | *enum(peer)* | The role of the peer (currently allowed only "peer") |
| `id` | no | *string* | The id of the peer |
| `db.hosts` | no | *[string]* | The list of database hosts |
| `db.bucket` | no | *string* | Database bucket |
| `db.username` | no | *string* | Database username |
| `db.password` | no | *string* | Database password |
| `kafka.hosts` | no | *[string]* | The list of Kafka broker hosts |
| `kafka.topics.pending` | no | *string* | The name of the topic for the new proposed blocks |
| `kafka.consumer.groupId` | no | *string* | The Kafka consumer group id to use |
| `kafka.consumer.fromOffset` | yes | *boolean* | If set true, Kafka consumer will fetch message from the given offset in the payloads |
| `kafka.consumer.autoCommit` | yes | *boolean* | The consumed messages are acked automatically by the Kafka consumer |
| `kafka.consumer.encoding` | yes | *string* | Kafka message encoding (`utf8`) |
| `kafka.consumer.keyEncoding` | yes | *string* | Kafka key message encoding (`utf8`) |
| `kafka.producer.partitionerType` | yes | *integer* | Partitioner type (default = 0, random = 1, cyclic = 2, keyed = 3, custom = 4), default 0 |
| `webconsole.enabled` | yes | *boolean* | Enable/disable the web console |
| `webconsole.host` | no | *string* | The ip address or the hostname of the web console server |
| `webconsole.port` | yes | *integer* | The web console server port |
| `logs.level` | yes | *enum(debug, info, warn, error)* | The log level to use |
| `logs.console` | yes | *boolean* | To show logs on the console too |
| `logs.path` | no | *string* | The path for .log files |
