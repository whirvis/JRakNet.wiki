# The client
The client is one of the most important parts of any networking protocol. Here, you will learn how to:
1. Create a client
2. Handle client events
3. Handle messages received by the client
4. Send messages to the server
5. Use the discovery system

# Creating the client
There are multiple ways of creating the client in JRakNet. The first way is to create an instance of the RakNetClient, this can be done with the following:
```java

```

The next way you can create a client is simply by extending the RakNetClient and using it's super functions along with overriding the RakNetClientListener's methods (RakNetClient implements the RakNetClientListener and uses itself as the listener by default)
```java

```


Keep in mind that there are many, many parameters that are not required and can be set automatically by the API. Because of this, there are multitudes of constructors that can instantiate the client. If you are not sure which parameter does which, look at the JavaDoc constructors. These will tell you exactly which parameter does what in order to help prevent confusion.

#Handling events in the client
This is the most important part of the client, as without the event system there is no way to even listen for when packets come in. If you are using a RakNetClient instance alone, create a class that implements RakNetClientListener and then use the ```setListener(RakNetClientListener)``` method so the specified class can listen for them. An example of this would be:
```java

```

If you're using the bundle method (simply extending the RakNetClient) then the listener is already set for you and all you have to do is @Override the methods you desire from the RakNetClientListener class. An example of this would be:
```java

```

#Sending messages to the server
TODO

#Using the discovery system
TODO