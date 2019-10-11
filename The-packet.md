The packet is one of the core concepts of networking. As such, it is used throughout all of JRakNet internally and by users of the API itself. Packets, by themselves, are simply containers of data. Containers of data like this have other names, such as buffer. However, packets are typically used to refer to chunks of data sent over a network (Or through USB, however that is not relevant here).

# Initializing the Packet
There are multiple ways to initialize a JRakNet packet. The ``Packet`` class has multiple constructs for data types that hold data, such as ``ByteBuf``, ``DatagramPacket``, ``byte[]``, and even the ``Packet`` type itself. When constructing a packet using another data container, the newly constructed packet will use it as reference when reading data. The same goes for when writing to the packet.

# Initialization examples

# Reading from and writing to the Packet
There are many reading methods within the ``Packet`` class. Most, if not every one of them have a corresponding write equivalent. These methods are very straight forward for the most part. However, some do function a bit differently than others. If a function seems to behave in an unexpected way, be sure to check the [JavaDocs] for it.