# What is RakNet?
RakNet is a networking protocol developed by JenkinsSoftware. It used to be a paid for API for video games and other software that need complicated networking utilities. However, it is now free to use with its source code available on [Github](https://github.com/OculusVR/RakNet) thanks to its purchase by the Oculus VR company. It was originally coded in a mix of Assembly, C, and C++ (primarily C++) with a linker for usage in C#.

# Why use RakNet?
RakNet is made for use by video games by taking advantages of the strengths of the UDP protocol and then implementing solutions for the weaknesses caused by UDP. A great example of this would be the reliability system, which will be talked about later.

# Why use JRakNet?
JRakNet is an implementation of the RakNet protocol, not a port of the RakNet source code. This implementation was made to be a simple as possible while still having the primary components found within RakNet. It is also one of the few implementations of RakNet made in Java. Some other implementations are [JRakLib](https://github.com/jython234/JRakLib), [JRakLibPlus](https://github.com/jython234/JRakLibPlus), [Go Mint's JRakNet](https://github.com/GoMint/JRakNet), and some others that I have not listed here.