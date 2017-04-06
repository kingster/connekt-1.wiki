We adopted a streaming approach to processing messages from the platform mediation store (i.e kafka). Building on akka-streams, we segregated logical processing blocks into stream components (i.e source / flow / sink). Underlying streams spawn actor instances for each stage according to the akka dispatcher configs specified.

#### Components and Execution
Processing a message involves following primary steps:
- Reading from source (i.e. `KafkaSource`)
- multiple mutation stages which enrich the message (i.e. `MapperFlow`)
- observing side-effects (i.e `Events`) possible in each `FlowStage`
- message termination at `Sink`

#### Topology
A message for a specific channel (i.e. push/email/..) is processed via a wired scheme of above components, which conceptually is termed as a `topology`.

![akka streams composition](https://puu.sh/vb2ak/3d7a80ead3.png)

Akka-streams enables designing stages that perform a specific task and a wiring dsl to compose the discrete stages into larger functioning stream components / runnable graphs.

Runnable graphs dictate the blueprint for the functioning of a complex processing. Allocating a dispatcher, materializer helps run the overall topology.