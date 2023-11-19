For each of the following steps, describe your results, give the syntax of the 
command you used, and, where appropriate, the output produced. Include screen 
captures as needed in your output. Be sure to label your results carefully,organize 
your results in the order of steps as given here, and answer each question in your 
report
## PART 1:
Construct an asynchronous communication (chat box session) between the clients 
Client-1 & Client-2.
I have deployed two scripts Client.py receives data when the invitation is 
accepted by the server.py, which serves data by delivering the invitation to the 
client. Following acceptance of the invitation, messages are exchanged between 
the server and client.
A server script performs a sequence of functions such as socket (), bind (), listen (), 
and accept () to communicate with the client.
1. socket() – creates a socket using the address family, socket type and protocol
2. bind() – binds the socket to the given address (hostname, and port number
pair)
3. listen() – enables a server to accept connections from the client(s)
4. accept() – waits and accepts connection requests from the client(s)
A client script performs socket(), and connect() to communicate with the server. 
The description
of each function used in the server script is given below:
5. Socket () – creates a socket using the address family, socket type and protocol.
6. Connect () – connects to a server socket at address.
## Server.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/6125187b-9028-49da-a33f-15c3377c3d62)
## client.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/d6e95e07-dcac-4c5a-8916-ef04eb1aa8cb)
## OUTPUT
Server.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/7b8e1ca2-7363-4cda-bb25-d5e1b6202d27)
client.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/dc3d8e64-864b-4f61-acc2-37644354dd25)

Run a Wireshark/ TCPdump at the SPAN/Promiscuous network switch port and 
identify the communication between the communicating entities (Admin, 
Client-1, and Client-2).
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/c786267e-8b0d-4e68-9244-57c65bc11cbf)
## PART 2:
The Client machines (Client-1 or client 2) and Admin machines are installed in 
different VMs or same. All the machines are interconnected through a network 
switch with different IP addresses. The admin runs a program that generates 
2048-bit RSA public and private keys for a Client that wants to communicate. 
Admin generates 2048-bit RSA public and private keys for Client-1 and Client-2. 
The private keys are distributed to client machines, and public keys are stored in a 
structure in the admin machine. When Client-1 wants to send a message to 
Client-2, it encrypts the messages with the public key of Client-2. Client-2 decrypts 
the message with its private key. A similar communication pattern from Client-2 
to Client-1 needs to be maintained.
RSA two way communication between 2 clients
Server.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/49ca3eb5-b0d4-43cb-9f18-255b2237c2d7)
Client.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/078d4241-5be4-46e1-b093-bff5e92a65c5)
## OUTPUT
server.py
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/7d07bf45-5b15-452b-9d5b-b2da3a1add5b)
Client terminal
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/14783649-d5f1-46fd-901e-9233ec80c263)
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/346ad7fa-d01c-40f6-901e-04d310958cc4)
## Wireshark analysis
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/4972cc55-d11c-4e22-b31b-b28058abc7ac)
This is the First Message Sent from Client1 (Port Number: 47660) to Client2 via 
Server (Port Number: 12345)
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/c2d94e38-167e-43d8-ad1f-f215f1a2d67c)
![image](https://github.com/ddeepika42/IP-LAB-/assets/59677495/cd67e5e0-bd3e-477e-b095-863fc4e3894d)



