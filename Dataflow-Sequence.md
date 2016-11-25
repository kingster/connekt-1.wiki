## Receptors

### Registration
```
Request(HTTP) -> Authentication/Authorisation (MySQL) -> Hbase
                                                      -> Couchbase
```

### Send (Recieve)
```
Request(HTTP) -> Authentication/Authorisation (MySQL) -> Hbase
                                                      -> Kafka
```

### Send (Dispatch PN)
```
Kafka -> Filter ~> Render ~> ChannelFormatter ~> ProviderPrepare ~> Dispatcher ~> ResponseHandler ~> FlowMetrics
```

### Send (Dispatch Email)
```
Kafka -> Render ~> ChannelFormatter ~> ChooseProvider ~> ProviderPrepare ~> Dispatcher ~> ProviderResponseFormatter ~> ResponseHandler ~> FlowMetrics
```


### Fetch
```
Request(HTTP) -> Authentication/Authorisation (MySQL) -+-> Filter Expired ~> Render OS ~> Response (HTTP)
                                                Hbase -+
```

### Realtime Reports
```
Request(HTTP) -> Authentication/Authorisation (MySQL) -+-> Response (HTTP)
                                            Couchbase -+
```

### Reports
```
Request(HTTP) -> Authentication/Authorisation (MySQL) -+-> Response (HTTP)
                                                Hbase -+
```
