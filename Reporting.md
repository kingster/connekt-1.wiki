For a multi-tenant platform serving billions of messages, insight into deliverability and failure is crucial.<br>
Building a reliable ETL pipe to analyze dispatch patterns is a challenge and couple that with real-time requirements.<br>

##### Key Reporting Requirements:
- ability to monitor dispatch/receipt/failure of messages
- provision for querying on multiple category of filters
- support for querying on clients' notion of a group of messages (we termed it as `contextId`)
- aggregate view on date / platform attributes / channel attributes

##### Approach
Since the reporting numbers are bucketed on `date`, we chose streaming update of figures as opposed to performing post-processing of events to evaluate numbers. `figures` (i.e. `tags`) are the queries that platform users are interested in. `tags` are computed using message event attributes. Caching store is used to keep the tags updated in real-time as streaming messages are processed.
