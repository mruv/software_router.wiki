
***
This is the breakdown of how the server, clients and routers work together. Before we dive into the explanation phase, we need to know a few things.

* **Programming language : _ANSI C_**
* **Sockets API : _Unix Berkeley Sockets_**
* **Protocol : _User Datagram Protocol (UDP)_**
* **Platform : _Unix / Linux_**

***
### **mode of operation**

***
### **UDP Packet structure**
The UDP packet send or received is a structure with the following variables: 
* source IP : _unsigned int_
* dest IP : _unsigned int_
* source port : _short_
* dest port : _short_
* packet type : _short_ (REG, REQ, CONF, ERROR, REPLY, DATA, ACK) ==> check the source code for more infor
* name : _char*_ (name of the client sending the packet)
* data : _char*_ (packet payload)