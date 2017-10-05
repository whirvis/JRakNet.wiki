# Server parameters
When creating the server, there are 4 main parameters that are needed to initialize the server.

| Parameter             | Required | Definition
| --------------------- | -------- | ----------
| `port`                | Yes | Which port the server will run on.
| `maxConnections`      | Yes | How many players can be connected at one time. If set to `-1`, an unlimited amount of players can join the server.
| `maximumTransferUnit` | No  | The amount of bytes that can be sent in a single packet. This value defaults to the value retrieved from `RakNetUtils.getMaximumTransferUnit()` which returns the lowest found value on the network card given that it is higher than the RakNet minimum maximum transfer unit.
| `identifier`          | No  | What is sent when the server is pinged by a client or the server broadcasts to the local network given broadcasting is enabled. This value defaults to `null`, which means that nothing will be sent out until an identifier is sent or overridden when responding to a ping.

# Starting the server
There are two ways to start the server. The first way to do so is using the `start()` method, which simply starts the server. The second way is using the `startThreaded()` method, which starts the server on it's own thread and returns the created thread. However, before starting the server, a listener must be set. This can be done using the `setListener()` method or `setListenerSelf()` method if you are extending the server.

# Listening for events
One of the most important parts of the `RakNetServer` is it's `RakNetServerListener`; which is used to listen for events related to the server. Since all we've done is start the server, the only two events that would be appropiate to go over would be the `onServerStart` and `onServerShutdown` methods. The `onServerStart` method is called when the server starts, and the `onServerShutdown` method is called when the server is stopped.