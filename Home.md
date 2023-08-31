Welcome to the CapabilitySyncer wiki!


Registering your Capability

```java
public ExampleMod(){
  ExampleHolderAttacher.register();
}
```

Registering your Sync Packet

```java
        SimpleEntityCapabilityStatusPacket.registerRetriever(ExampleHolderAttacher.RESOURCE_LOCATION, ExampleHolderAttacher::getHolderUnwrap);
```