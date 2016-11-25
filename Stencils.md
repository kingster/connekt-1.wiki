Stencils can be either [Groovy](http://groovy-lang.org) or [Apache Velocity](https://velocity.apache.org/) based.

### Groovy Stencils 
Should follow the following format: 

```groovy
package com.flipkart.connekt.commons.entities.fabric;

import com.fasterxml.jackson.databind.node.JsonNodeFactory;
import com.fasterxml.jackson.databind.node.ObjectNode;
import groovy.json.*

public class SampleAppGroovy implements GroovyFabric {
     public Object compute(String id, ObjectNode context) {
		return context.toString();
    }
}

```

### Velocity Stencils 

This stencils return's string or expected object as per use-case. Example

```velocity
Hello <b> $name </b> !

This is html body 
```