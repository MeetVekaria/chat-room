# 💬 chatRoom

A lightweight **multi-client chat room** built in **C++** using `Boost.Asio`.  
Designed for learning and experimenting with **asynchronous I/O** and **multi-threaded networking**.  

---

## 🚀 What is chatRoom?  

Think of it as a minimal **chat server + client** system.  
It:  
- Accepts **multiple client connections** simultaneously.  
- Uses **non-blocking communication** so no client ever gets "stuck".  
- Provides a **room abstraction** for message broadcasting.  
- Encapsulates **message handling** (encode, decode, delivery).  

---

## ✨ Highlights  

- **Asynchronous Networking** → Powered by `Boost.Asio` (non-blocking reads/writes).  
- **Threading Model** → Separate threads for client input & server I/O.  
- **Room Management** → Keeps track of participants & delivers messages reliably.  
- **Encapsulated Messages** → Self-contained objects with header/body parsing.  

---

## 🏗️ Core Building Blocks  

- **`Session`** → Represents an active client. Handles async read/write on its socket.  
- **`Room`** → Chat room container. Manages joins, leaves, and broadcasts.  
- **`Message`** → Encodes/decodes chat messages (header + body).  
- **`Server`** → Accepts new connections and wires them into a `Room`.  
- **`Client`** → Connects to server, sends user input, and receives broadcasts.  

---

## 🔑 Key Concepts  

### ⚡ Async I/O  
- Non-blocking socket operations (`async_read`, `async_write`).  
- Server continues running even if one client is slow.  

### 🧵 Threading  
- Input thread → Handles keyboard input.  
- I/O thread → Runs Boost.Asio event loop.  

### 📡 Message Flow  
1. Client writes to socket.  
2. Server reads & wraps into `Message`.  
3. `Room` broadcasts to all sessions.  
4. Each session queues the message.  
5. Session writes back to client socket.  

---

## 📐 Low-Level Design (LLD)  

```mermaid
classDiagram
    class Session {
        +start()
        +deliver(Message)
        +async_read()
        +async_write()
    }

    class Room {
        +join(Session)
        +leave(Session)
        +broadcast(Message)
    }

    class Message {
        +encodeHeader()
        +decodeHeader()
        +getBody()
    }

    class Server {
        +accept_connection()
    }

    class Client {
        +async_read()
        +send_input()
    }

    Session --> Room
    Room --> Message
    Server --> Session
    Client --> Message
```

# 🛠️ Build & Run - chatRoom

To build and run the project, follow these steps in your terminal:  

```bash
# Clone the repository
git clone <repo_url>
cd chatRoom

# Build the project
make

# Start the server on port 8080
./chatApp 8080

# (In another terminal) Start a client connected to the same port
./clientApp 8080
