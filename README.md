# TFTP File Transfer Project using C

Implementation of a simple **Trivial File Transfer Protocol (TFTP)** application using **UDP sockets in C**.
The project supports reliable file transfer between a client and server using **PUT** and **GET** operations.

---

# 📌 Project Overview

This project demonstrates how the **TFTP protocol** works internally using:

* UDP Socket Programming
* Client-Server Communication
* File Transfer Mechanism
* Packet-based Data Transmission
* Acknowledgement Handling
* Error Checking

The application allows users to:

* Connect to a TFTP server
* Upload files to server (`PUT`)
* Download files from server (`GET`)
* Select transfer modes
* Disconnect safely

---

# 🛠 Technologies Used

* **Language:** C
* **Protocols:** UDP / TFTP
* **Concepts Used:**

  * Socket Programming
  * File Handling
  * Structures & Unions
  * Packet Framing
  * Network Programming
  * Client-Server Architecture

---

# 📂 Project Structure

```text id="bzs8ga"
TFTP/
├── TFTP_CLIENT/
│   ├── tftp_client.c
│   ├── tftp_client.h
│   ├── tftp.h
│   └── file.txt
│
├── TFTP_SERVER/
│   ├── tftp_server.c
│   ├── tftp.h
│   └── file.txt
│
└── description.txt
```

---

# 🌐 About TFTP

TFTP (Trivial File Transfer Protocol) is a simple file transfer protocol that works on:

* **UDP Port:** 69 (custom port used here: 6969)
* Lightweight communication
* No authentication mechanism
* Small packet-based transfer

Unlike TCP:

* UDP does not guarantee delivery
* Therefore acknowledgements are managed manually

---

# ⚙️ Features

* UDP-based communication
* File upload (`PUT`)
* File download (`GET`)
* Transfer mode selection:

  * Default
  * Octet Mode
  * NetASCII Mode
* Block number handling
* Packet acknowledgement system
* Client IP and Port validation
* Error handling for missing files

---

# 🔍 Working Principle

## Client Side

The client:

1. Creates UDP socket
2. Connects to server
3. Sends:

   * Read Request (RRQ)
   * Write Request (WRQ)
4. Sends/receives data packets
5. Waits for ACK packets
6. Handles retransmission logic

---

## Server Side

The server:

1. Waits for client requests
2. Receives RRQ/WRQ packets
3. Opens requested file
4. Sends acknowledgements
5. Transfers data packets
6. Closes connection after transfer completion

---

# 📦 Packet Structure

The project uses different packet types:

| Packet Type | Purpose            |
| ----------- | ------------------ |
| RRQ         | Read Request       |
| WRQ         | Write Request      |
| DATA        | File data transfer |
| ACK         | Acknowledgement    |
| ERROR       | Error handling     |

---

# 🚀 Compilation

## Compile Client

```bash id="wj9q2u"
gcc tftp_client.c -o client
```

## Compile Server

```bash id="e1jlwm"
gcc tftp_server.c -o server
```

---

# ▶️ Running the Program

## Start Server

```bash id="4b1jrp"
./server
```

Output:

```text id="1g3m0n"
TFTP Server listening on port 6969...
SERVER WAITING FOR REQUEST...
```

---

## Start Client

```bash id="ex3rdi"
./client
```

---

# 📋 Client Menu

```text id="j06otv"
Main Menu:
    1.Connect
    2.Put
    3.Get
    4.Mode
    5.Disconnect
```

---

# 🔼 PUT Operation (Upload File)

Example:

```text id="5wbk4y"
Enter file name:
file.txt
```

The client:

* Reads file
* Sends WRQ request
* Transfers data packets
* Waits for ACK from server

---

# 🔽 GET Operation (Download File)

The client:

* Sends RRQ request
* Receives packets from server
* Stores received data into local file

---

# 🔄 Transfer Modes

## 1. Default Mode

Standard transfer mode.

## 2. Octet Mode

Binary file transfer mode.

## 3. NetASCII Mode

Text file transfer with ASCII conversion.

---

# 🧠 Important Concepts Implemented

* UDP Socket Communication
* `sendto()` and `recvfrom()`
* IP Address Validation
* Port Validation
* File Descriptor Operations
* Packet-based File Transfer
* ACK Synchronization
* Block Number Management

---

# 📸 Sample Execution

## Client

```text id="8m0nsl"
1.Connect
Enter IP address to connect: 127.0.0.1
Enter PORT number: 6969

CONNECTED TO SERVER
```

## Server

```text id="3lq4l8"
TFTP Server listening on port 6969...
SERVER WAITING FOR REQUEST...
```

---

# 🔐 Reliability Mechanism

Since UDP does not guarantee delivery:

* ACK packets are used
* Block numbers track packet sequence
* Transfer completion is verified manually

---

# 📚 Learning Outcomes

This project helps in understanding:

* Network Programming in C
* UDP Socket Communication
* TFTP Protocol Internals
* File Transfer Mechanism
* Packet Framing
* Real-time Client-Server Communication

---

# 👨‍💻 Author

**Blesswin E Vinoy**

Electronics and Communication Engineering

---

# 🎯 Future Improvements

* Timeout and retransmission handling
* Multi-client support using threads
* Encryption support
* GUI-based client
* Better error packet implementation
* Support for larger file transfer
