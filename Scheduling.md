### About

Connekt uses [chronosq](https://github.com/Flipkart-incubator/chronosq) a highly Scalable, HA scheduler to provide scheduling support to its clients.  

### How does it work ?

We use HBase & Customised Version of Kafka Sink to support scheduling. A request needs to be at least 2 minutes in the future to be eligible to be scheduled. One a request becomes eligible, it's scheduled to `chronosq` with both the destination queueName which is client-specific and the original payload. This two information is serialised and persisted to HBase by chronosq based on the time partition. 

HA Workers are run by connekt, which keeps dequeuing events for which time has elapsed, and sends it back to the handler. It is at this point when the serialised information is deserialized and send to the Kafka sink with proper queueName and payload which then flows through the normal topology and gets send out.

### Chronosq Flow

![chronosQ-Architecture](https://img1a.flixcart.com/www/email/images/20161110-174205-chronosQ-Architecture.jpg)