<br><br>
![Pn Data Flow](https://img1a.flixcart.com/www/email/images/20171003-144628-connekt.dataflow.png)
<br>

##### Receptors:
- Request from the clients is received in receptors HTTP endpoints
- Basic validation of the request payload
- Get deviceId details from cache/hbase in case of unknown os
- Schedule in barklice or write to kafka depending on scheduleTs of communication
- Save the communication to Hbase
- Increase count for received in couchbase for reporting

##### Busybees:
- Busybees reads from Kafka and starts processing via akka-streams
- Formatting as par provider contract, controls parallelism to call provider and - writes response from provider to kafka for callback handling 
- Increase count for response from provider  in couchbase for reporting

##### Firefly:
- Based on subscriptions saved in Mysql, saves in Hbase, pushes to Specter or - - HTTP endpoint, kafka, etc
