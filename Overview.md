
***
This is the breakdown of how the server, clients and routers work together. Before we dive into the explanation phase, we need to know a few things.

* Programming language : _ANSI C_
* Sockets API : _Unix Berkeley Sockets_
* Protocol : _User Datagram Protocol (UDP)_
* Platform : _Unix / Linux_

***
### **UDP Packet struct**
The UDP packet send or received is a **C struct** with the following variables: 
* source IP : _unsigned int_
* dest IP : _unsigned int_
* source port : _short_
* dest port : _short_
* packet type : _short_ (REG, REQ, CONF, ERROR, REPLY, DATA, ACK) ==> check the source code for more infor
* name : _char*_ (name of the client sending the packet)
* data : _char*_ (packet payload)

***

### **Mode of operation**
The _server_ keeps an array of client login information (name and password) in a file. When the server is started, it initializes a password database using the password file. This database is an array of objects of the type **struct Database**. Each array element has two variables : name and password.

In short, the _server_ : 
1. starts...
2. initializes password database, using a file and creates a Register for storing the IP, port and name of the successfully registered client.
3. waits a _client_ to send a REG packet
4. if it receives a REG packet, it checks whether the _client_ is in the password database.
5. if _client_ found, a CONF packet is send to the _client_, else an ERROR packet is send
6. if ERROR packet is send back to the _client_, execution goes back to step 3.
7. else if a CONF is send to the _client_ , the server adds the client to the Register then waits for a REQ packet from the same _client_.
8. the _client_ sends a REQ to request for an IP address of another _client_. The name of the _client_ for which the IP address is to be retrieved is specified in the _data_ field of the REQ packet.
9. if the _client_ name is found in the Register, the server replies to the _client_ request using a REPLY packet. The data field of the REPLY packet is set to IP associated with the _client_ name specified in the data field of the REQ packet from the connected _client_.
10. else , the server sends an ERROR packet to the _client_.
11. execution goes back to step 3.

A _client_ : 

1. sends a REG (registration packet to the server) ==> a client must first register with the _server_
2. if a CONF packet is received from the _server_, sends a REQ packet to the _server_ ==> get the IP of another client from _server's_ Register cache
3. else if an ERROR packet is received , exit
4. if CONF is received and REQ send, wait for a REPLY / ERROR packet
5. if ERROR received, exit
6. else if REPLY is received, its time to send data to another client, via (a) router(s).
7. open a file
8. send line after line to the other client via a router, using DATA packets.

A _router_ : 

1. starts
2. initializes a Neighbours database using a neighbours file ==> PCs directly connected to the router { IP, port}
3. waits for a DATA packet from a client or a neighboring router
4. if packet received, the _router_ checks the dest IP and dest port fields of the packet to see whether a client with same ip and port exists in the Neighbors database
5. if a match is found, the _router_ forwards the packet to the client
6. else, the _router_ forwards the packet to a neighboring _router_
7. goto 3.

***
