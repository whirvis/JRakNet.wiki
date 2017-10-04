# Server pings
When the server is pinged, it is expected to respond to the client pinging it. While it is completely possible to ignore them and simply use a pre-set identifier, it is also completely possible to dynamically respond to a ping when needed to. This can be done using the all-powerful `RakNetServerListener`, which is an interface full of (`default`) methods that can be overridden to effectively use the server API.

# The ServerPing object
The method we will be looking at today will be the `handlePing()` method. This method has one parameter, which is the `ServerPing` object. This object has a few methods which are important to handling said ping.

| Method              | Definition |
| ------------------- | ---------- |
| getSender()         | Returns the address of the sender                                                               
| getIdentifier()     | Returns the identifier that will be sent back to the client                                         
| setIdentifier()     | Sets the identifier that will be sent back to the client                                            
| getConnectionType() | Returns the protocol implementation of the ping sender, will most likely be either VANILLA or JRAKNET