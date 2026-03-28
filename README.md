# Multithreaded Java Chat System 💬

A robust, real-time chat application built using **Java Sockets (TCP/IP)**. This project demonstrates a scalable **Server-Client architecture** capable of handling multiple simultaneous users through high-performance multithreading.

🏗️ System Architecture
The application is split into two main components:
1. **ChatServer:** Acts as the central hub. It listens for incoming connections and spawns a dedicated handler thread for each client.
2. **ChatClient:** The user interface that connects to the server. It uses asynchronous threads to send and receive messages simultaneously without blocking the console.


 ✨ Key Features
- **Reliable Messaging:** Uses TCP protocol to ensure zero packet loss.
- **Concurrent Users:** Supports multiple clients chatting in the same "room."
- **Thread Safety:** Implements synchronized broadcast logic to prevent data corruption.
- **Self-Echo Filtering:** Intelligently identifies the sender to prevent duplicate message displays.
- **Auto-Logging:** (Optional) Capability to log chat history to a text file.

### Prerequisites
- Java Development Kit (JDK) 8 or higher installed.

### Installation & Execution
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/bhumikatelkunte/Java-TCP-Multithreaded-Chat.git](https://github.com/bhumikatelkunte/Java-TCP-Multithreaded-Chat.git)
   cd Java-TCP-Multithreaded-Chat

   Compile the source files:
javac ChatServer.java
ChatClient.java

Start the Server:
java ChatServer

Run Clients (Open multiple terminals):
java ChatClient

🛠️ Tech Stack

    Language: Java
    Networking: java.net.ServerSocket, java.net.Socket
    Concurrency: java.lang.Thread, Runnable
    I/O Streams: BufferedReader, PrintWriter

🧠 Engineering Challenges Overcome

Originally, this project was attempted using UDP Multicast. However, due to OS-level firewall restrictions and network interface routing issues on Windows,
I transitioned the architecture to TCP Sockets. This move ensured 100% reliability and cross-system compatibility.
