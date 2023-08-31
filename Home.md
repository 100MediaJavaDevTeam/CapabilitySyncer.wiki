Welcome to the CapabilitySyncer wiki!


Registering your Capability

Structuring your Capability:
You can find Examples [here](https://github.com/100MediaJavaDevTeam/CapabilitySyncer/tree/1.19.x/src/main/java/dev/_100media/capabilitysyncer/example)



```java
public ExampleMod(){
  ExampleHolderAttacher.register();
}
```

Registering your Sync Packet
(call this wherever you register your packets)
```java
SimpleEntityCapabilityStatusPacket.registerRetriever(ExampleHolderAttacher.RESOURCE_LOCATION, ExampleHolderAttacher::getHolderUnwrap);
```

Using your Capability
```java
ExampleHolderAttacher.getHolder(example_object).ifPresent(
  holder -> {
    holder.getValue();
    holder.setValue(value);
  }
);
```