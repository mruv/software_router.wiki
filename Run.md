***
### **client**

a _client_ takes several command line args. The _long switches_ used are:

* **--client-port**   --> the _port_ of this client
* **--client-name**   --> the _name_ of this client
* **--client-pwd**    --> the _password_ of this client
* **--server-ip**     --> the IP _address_ of the server (Registration server)
* **--server-port**   --> the _port_ of the server
* **--router-ip**     --> the _IP address_ of the router directly connected to the client
* **--router-port**   --> the port of the router
* **--other-client-name**  --> the name of the client to send data to
* **--other-client-port**  --> the port of the client to send data to

**e.g**

**./client**  _--client-port_  **9999**  _--client-name--_  **rubben**  _--client-pwd_  **mirage222**  _--server-ip_  **10.277.12.1**  _--server-port_  **4444**  _--router-ip_  **10.277.100.1**  _--router-port_  **6666**  _--other- client-name_  **mwendwa**  _--other-client-port_  **9988**


***
### **server**

The server takes a single argument as parameter : port

**e.g**

**./server**  _4444_

***
### **router**

Starting the router is as simple as starting the server. The router takes 3 command line arguments:

* **port**
* **neighboring router IP**
* **neighboring router port**

**e.g**

**./router**  _6667_  _10.277.100.1_  _6666_

 
***

**_Corrections, questions and suggestions always welcome [ vrubben@outlook.com ]_**

***