# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM

SERVER.PY
import socket

s = socket.socket()

s.bind(('localhost', 5000))

s.listen(5)

print("Waiting for connection...")

c, addr = s.accept()

print("Connected to", addr)

while True:

    ClientMessage = c.recv(1024).decode()

    if not ClientMessage:
        break

    print("Client :", ClientMessage)

    c.send(ClientMessage.encode())

c.close()

s.close()


CILENT.PY


import socket

s = socket.socket()

s.connect(('localhost', 5000))

while True:

    msg = input("Client > ")

    if msg == "exit":
        break

    s.send(msg.encode())

    print("Server >", s.recv(1024).decode())

s.close()

## OUPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e0498982-2617-4a41-af88-8755a4e5af19" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
