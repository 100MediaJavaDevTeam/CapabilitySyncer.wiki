Welcome to the CapabilitySyncer wiki!


Registering your Capability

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