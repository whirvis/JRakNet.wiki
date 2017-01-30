Clients are an essential part of networking in video games, without them, servers would have no players! A client is a machine that is connecting to a host machine.

# The client listener
Client's using the RakNet protocol have many features built in ready to use that are extremely easy to use, but before we get into them we need to learn about the listener that the client will be using. Like it's server counterpart, it is a listener itself but it can have another one set to use. The methods that can be override in the listener interface are:
```java
public void handlePacket(RakNetServerSession session, RakNetPacket packet, int channel);
public void onAcknowledge(RakNetServerSession session, Record record, Reliability reliability, int channel, RakNetPacket packet);
public void onConnect(RakNetServerSession session);
public void onDisconnect(RakNetServerSession session, java.lang.String reason);
public void onExternalServerAdded(java.net.InetSocketAddress address);
public void onExternalServerIdentifierUpdate(java.net.InetSocketAddress address, Identifier identifier);
public void onExternalServerRemoved(java.net.InetSocketAddress address);
public void onHandlerException(java.net.InetSocketAddress address, java.lang.Throwable throwable);
public void onNotAcknowledge(RakNetServerSession session, Record record, Reliability reliability, int channel, RakNetPacket packet);
public void onServerDiscovered(java.net.InetSocketAddress address, Identifier identifier);
public void onServerForgotten(java.net.InetSocketAddress address);
public void onServerIdentifierUpdate(java.net.InetSocketAddress address, Identifier identifier);
public void onThreadException(java.lang.Throwable throwable);
public void onWarning(Warning warning);
```

# How to use the listener methods
Woo, that's a lot of methods! But don't worry, these will all be explained in detail on what they do, and what to do with them. In order to use these methods, your class must either extend RakNetClient and then override these methods, or you must have an class implementing the RakNetClientListener interface and binding that to the client object using `client.setListener(listener);`. Now, let's look at each of these methods shall we?

- `handlePacket(RakNetServerSession session, RakNetPacket packet, int channel)`
    - This method is called when a client receives a packet from the server it is connected to. This method is pretty straight-forward, you simply use this method to handle received packets.
- `onAcknowledge(RakNetServerSession session, Record record, Reliability reliability, int channel, RakNetPacket packet)`
    - This method is called when a packet is confirmed to have been received by the server the client is connected to. This method is useful for when you simply want to know if data has been received. However, if you are wanting to make sure a packet gets sent successfully, DO NOT USE THIS METHOD TO DETERMINE WHETHER OR NOT YOU SHOULD RESEND ONE. Instead, send the packet using one of the RELIABLE reliabilities. In order for this method to work, you must also make sure the packet is sent with the _REQUIRES_ACK_RECEIPT version
- `onConnect(RakNetServerSession session)`
    - This method is called when a client successfully connects to the server, this is a good way to know when you should start sending data to the server
- `onDisconnect(RakNetServerSession session, java.lang.String reason)`
    - This method is called when a client is disconnected from the server it is connected to, a reason is given as to why the disconnection occured
- `onExternalServerAdded(java.net.InetSocketAddress address)`
    - This method is called when an external server that will be pinged for it's identifier has been added to the external server list, this is good for games where you might want to show info about servers in the game menu
- `onExternalServerIdentifierUpdate(java.net.InetSocketAddress address, Identifier identifier)`
    - This method is called when an identifier for an external server in the list has new data for it's identifier, this method is crucial to tracking data about the external server that the client is pinging
- `onExternalServerRemoved(java.net.InetSocketAddress address)`
    - This method is called when an external server is removed from the list of servers that will be pinged for their identifier
- `onHandlerException(java.net.InetSocketAddress address, java.lang.Throwable throwable)`
    - This method is called when an exception has been thrown in the Netty handler for the client, this method gives the address that caused it and the exception that was thrown. If this method is not overridden by default the exception will be printed out
- `onNotAcknowledge(RakNetServerSession session, Record record, Reliability reliability, int channel, RakNetPacket packet)`
    - This method is called when a packet that requires and ack receipt is not received by the server
- `onServerDiscovered(java.net.InetSocketAddress address, Identifier identifier)`
    - This method is called when the client has it's server discovery enabled and it discovers a server on the local network
- `onServerForgotten(java.net.InetSocketAddress address)`
    - This method is called when the client can no longer find the server that it has found earlier on the local network
- `onServerIdentifierUpdate(java.net.InetSocketAddress address, Identifier identifier)`
    - This method is called when a server that has already been discovered has a new Identifier, this method is used to make sure duplicates aren't listed in the client local server list
- `onThreadException(java.lang.Throwable throwable)`
    - This method is called when an exception is thrown in the separate thread that the client is running on, take note that this will only ever be called if the client is connected to the server using `connectThreaded()`
- `onWarning(Warning warning)`
    - This method is called when something that might cause an error is found by the client

# How to use the client methods
