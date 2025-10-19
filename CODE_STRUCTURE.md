# EternalTerminal Code Structure

## Overview

EternalTerminal is a remote terminal that automatically reconnects. The codebase is organized into three main layers: **base networking**, **terminal logic**, and **protocol definitions**.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Client (et)                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  TerminalClient.cpp                                   │  │
│  │  - Handles user terminal I/O                          │  │
│  │  - Sends terminal data to server                      │  │
│  │  - Manages reconnection                               │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓ SSH (initial handshake)
                            ↓ TCP port 2022 (encrypted data)
┌─────────────────────────────────────────────────────────────┐
│                   Server (etserver)                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  TerminalServer.cpp                                   │  │
│  │  - Accepts client connections                         │  │
│  │  - Routes data between client and terminal           │  │
│  │  - Manages multiple clients                           │  │
│  └──────────────────────────────────────────────────────┘  │
│                            ↓ FIFO/socket                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  etterminal                                           │  │
│  │  - Runs as user                                       │  │
│  │  - Hosts actual terminal (pty)                        │  │
│  │  - Executes shell commands                            │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

### `/src/base/` - Core Networking Layer

The foundation that everything else builds on. Handles low-level networking, encryption, and reliable data transfer.

#### **Connection Management**
- **`Connection.hpp/cpp`** - Base class for all connections
  - Socket lifecycle management
  - Send/receive data
  - Error handling

- **`ClientConnection.hpp/cpp`** - Client-side connection logic
  - Connects to server
  - Handles reconnection after network drops
  - Maintains client ID and session state

- **`ServerConnection.hpp/cpp`** - Server-side connection logic
  - Listens for client connections
  - Manages multiple client sessions
  - Maps client IDs to connections

- **`ServerClientConnection.hpp/cpp`** - Per-client state on server
  - Stores backed reader/writer for each client
  - Handles individual client lifecycle

#### **Reliable Data Transfer**
- **`BackedReader.hpp/cpp`** - Buffered reading with sequence numbers
  - Buffers incoming data
  - Tracks sequence numbers
  - Replays missed packets on reconnect

- **`BackedWriter.hpp/cpp`** - Buffered writing with sequence numbers
  - Buffers outgoing data
  - Assigns sequence numbers
  - Retransmits lost packets on reconnect

**How it works:** When network drops, both sides remember sequence numbers. On reconnect, they exchange "what's your last sequence?" and replay any missing packets.

#### **Security**
- **`CryptoHandler.hpp/cpp`** - Encryption/decryption
  - Uses libsodium (modern crypto)
  - Encrypts all data after SSH handshake
  - Each client has unique encryption key

#### **Socket Abstraction**
- **`SocketHandler.hpp/cpp`** - Base socket interface
- **`TcpSocketHandler.hpp/cpp`** - TCP/IP sockets
- **`UnixSocketHandler.hpp/cpp`** - Unix domain sockets
- **`PipeSocketHandler.hpp/cpp`** - Named pipes (FIFO)

These provide a common interface for different transport types.

#### **Utilities**
- **`LogHandler.hpp/cpp`** - Logging system (uses easylogging++)
- **`DaemonCreator.hpp/cpp`** - Daemonization (background process)
- **`RawSocketUtils.hpp/cpp`** - Low-level socket operations
- **`TunnelUtils.hpp/cpp`** - Port forwarding helpers

---

### `/src/terminal/` - Terminal Logic

The ET-specific logic that makes persistent terminals work.

#### **Client Components**
- **`TerminalClient.hpp/cpp`** - Main client logic
  - Connects to server
  - Reads from local terminal (stdin/stdout)
  - Sends data to server
  - Handles window resize events
  - Manages port forwarding

- **`TerminalClientMain.cpp`** - Entry point for `et` binary
  - Parses command-line arguments
  - Reads SSH config files
  - Initializes client

#### **Server Components**
- **`TerminalServer.hpp/cpp`** - Main server logic
  - Listens on port 2022
  - Accepts client connections
  - Routes data between client and etterminal
  - Manages client registry

- **`TerminalServerMain.cpp`** - Entry point for `etserver` binary
  - Daemonizes server
  - Loads configuration (/etc/et.cfg)
  - Starts server loop

#### **Terminal Process**
- **`UserTerminalHandler.hpp/cpp`** - Manages terminal session
  - Runs in `etterminal` process
  - Creates pseudo-terminal (pty)
  - Forwards terminal I/O
  - Handles terminal state (window size, etc.)

- **`TerminalMain.cpp`** - Entry point for `etterminal` binary
  - Launched via SSH
  - Registers with etserver
  - Waits for client connection

#### **Connection Setup**
- **`SshSetupHandler.hpp/cpp`** - SSH integration
  - Launches etterminal via SSH
  - Exchanges client ID and passkey
  - Establishes secure connection

#### **Routing**
- **`UserTerminalRouter.hpp/cpp`** - Routes packets between components
  - Terminal data: client ↔ etterminal
  - Port forwarding: client ↔ destination
  - Control messages: init, keepalive, etc.

#### **Jumphost Support**
- **`UserJumphostHandler.hpp/cpp`** - Proxy through intermediate server
  - Launched when `--jumphost` is used
  - Forwards all traffic transparently
  - Enables access to servers behind firewalls

#### **Helpers**
- **`ServerFifoPath.hpp/cpp`** - Determines etserver communication path
  - `/var/run/etserver.idpasskey.fifo` (root)
  - `$XDG_RUNTIME_DIR/etserver/...` (user)

- **`TelemetryService.hpp/cpp`** - Crash reporting (Sentry)
- **`ParseConfigFile.hpp`** - SSH config parser

---

### `/src/terminal/forwarding/` - Port Forwarding

Implements SSH-like port forwarding over ET connection.

- **`PortForwardHandler.hpp/cpp`** - Main forwarding controller
  - Parses port forward specs (e.g., "8080:8080")
  - Creates source and destination handlers
  - Routes forwarded traffic

- **`ForwardSourceHandler.hpp/cpp`** - Listens on source port
  - Forward: listens on client
  - Reverse: listens on server
  - Accepts connections
  - Sends destination requests

- **`ForwardDestinationHandler.hpp/cpp`** - Connects to destination
  - Opens connection to target port
  - Forwards data bidirectionally
  - Handles connection lifecycle

**Example Flow:**
```
Client (localhost:8080) → ForwardSourceHandler
    → PortForwardDestinationRequest packet
    → Server → ForwardDestinationHandler → Server (localhost:80)
```

---

### `/src/htm/` - Headless Terminal Multiplexer

A tmux/screen alternative built into ET.

- **`HtmClient.hpp/cpp`** - HTM client (`htm` binary)
- **`HtmServer.hpp/cpp`** - HTM server (`htmd` binary)
- **`MultiplexerState.hpp/cpp`** - Manages multiple terminal sessions
- **`TerminalHandler.hpp/cpp`** - Handles individual terminal
- **`IpcPairClient/Server/Endpoint.hpp/cpp`** - IPC for multiplexer

Less commonly used than the main ET functionality.

---

### `/proto/` - Protocol Definitions

Protocol Buffers define the wire format for all messages.

#### **`ET.proto`** - Core protocol
```protobuf
message ConnectRequest {
  optional string clientId = 1;    // Unique client identifier
  optional int32 version = 2;      // Protocol version
}

message ConnectResponse {
  optional ConnectStatus status = 1;  // NEW_CLIENT, RETURNING_CLIENT, etc.
}

message SequenceHeader {
  optional int32 sequenceNumber = 1;  // For reconnection
}

message CatchupBuffer {
  repeated bytes buffer = 1;  // Missed packets
}
```

#### **`ETerminal.proto`** - Terminal protocol
```protobuf
message TerminalBuffer {
  optional bytes buffer = 1;  // Terminal I/O data
}

message TerminalInfo {
  optional int32 row = 2;      // Window size
  optional int32 column = 3;
}

message PortForwardDestinationRequest {
  optional SocketEndpoint destination = 1;  // Where to forward
  optional int32 fd = 2;                    // Socket descriptor
}

message PortForwardData {
  optional int32 socketid = 2;  // Which forwarded connection
  optional bytes buffer = 3;    // Data to forward
  optional bool closed = 5;     // Connection closed?
}
```

CMake automatically generates C++ code from these:
- `build/ET.pb.h` / `build/ET.pb.cc`
- `build/ETerminal.pb.h` / `build/ETerminal.pb.cc`

---

## Data Flow Examples

### **1. Initial Connection**

```
1. User runs: et localhost
   ↓
2. TerminalClient connects to etserver port 2022
   ↓
3. TerminalClient launches etterminal via SSH:
   ssh localhost echo 'XXX...' | etterminal
   ↓
4. etterminal registers with etserver (via FIFO):
   Sends TerminalUserInfo with clientId and passkey
   ↓
5. TerminalClient sends ConnectRequest with clientId
   ↓
6. TerminalServer matches clientId, sends ConnectResponse
   ↓
7. Connection established!
   ↓
8. Terminal data flows:
   User types → TerminalClient → (encrypted) → TerminalServer 
   → (FIFO) → etterminal → actual shell
   
   Shell output → etterminal → (FIFO) → TerminalServer 
   → (encrypted) → TerminalClient → User's screen
```

### **2. Reconnection**

```
1. Network drops (WiFi switch, laptop sleep, etc.)
   ↓
2. Both sides notice socket closed
   ↓
3. Client attempts reconnect (sends same clientId)
   ↓
4. Server recognizes RETURNING_CLIENT
   ↓
5. Both sides exchange SequenceHeader:
   "Last I heard from you was sequence 1234"
   ↓
6. Both sides send CatchupBuffer with missed packets
   ↓
7. BackedReader/Writer replay missed data
   ↓
8. Terminal session continues exactly where it left off!
```

### **3. Port Forwarding**

```
User runs: et localhost -t 8080:80

1. Client listens on localhost:8080
   ↓
2. User connects to localhost:8080 (e.g., curl)
   ↓
3. ForwardSourceHandler accepts connection
   ↓
4. Sends PortForwardDestinationRequest to server
   ↓
5. Server's ForwardDestinationHandler connects to localhost:80
   ↓
6. Data flows bidirectionally:
   User app → Client:8080 → PortForwardData packets 
   → Server:80 → Actual web server
   
   Web server → Server:80 → PortForwardData packets 
   → Client:8080 → User app
```

---

## Key Design Patterns

### **1. Backed Reader/Writer Pattern**
Provides TCP-like reliability over reconnectable connections:
- Assigns sequence number to each packet
- Buffers packets in memory
- On reconnect, replays any packets the other side missed

### **2. Handler Pattern**
Different handlers for different scenarios:
- `UserTerminalHandler` - Normal terminal session
- `UserJumphostHandler` - Proxy through jumphost
- `ForwardSourceHandler` - Listen for port forward connections
- `ForwardDestinationHandler` - Connect to forwarded destination

### **3. Router Pattern**
`UserTerminalRouter` routes packets by type:
- `TERMINAL_BUFFER` → terminal
- `PORT_FORWARD_DATA` → port forwarding handler
- `TERMINAL_INFO` → window resize handler

### **4. Socket Abstraction Pattern**
Common interface for different transports:
- TCP for client ↔ server
- FIFO for server ↔ etterminal
- Unix sockets for testing

---

## Important Classes at a Glance

| Class | Purpose | Used By |
|-------|---------|---------|
| `TerminalClient` | Main client logic | `et` binary |
| `TerminalServer` | Main server logic | `etserver` binary |
| `UserTerminalHandler` | Terminal session manager | `etterminal` binary |
| `ClientConnection` | Client-side connection | `TerminalClient` |
| `ServerConnection` | Server-side listener | `TerminalServer` |
| `BackedReader` | Reliable reading | Both client and server |
| `BackedWriter` | Reliable writing | Both client and server |
| `CryptoHandler` | Encryption | Both client and server |
| `PortForwardHandler` | Port forwarding | Both client and server |
| `SshSetupHandler` | SSH integration | `TerminalClient` |

---

## Where to Start for Common Tasks

### **Add a new client feature**
→ Modify `src/terminal/TerminalClient.cpp`

### **Add a new server feature**
→ Modify `src/terminal/TerminalServer.cpp`

### **Change the protocol**
→ Edit `proto/ETerminal.proto`, rebuild

### **Improve reconnection logic**
→ Check `src/base/BackedReader.cpp` and `BackedWriter.cpp`

### **Add encryption options**
→ Modify `src/base/CryptoHandler.cpp`

### **Add port forwarding features**
→ Check `src/terminal/forwarding/PortForwardHandler.cpp`

### **Fix SSH integration**
→ Modify `src/terminal/SshSetupHandler.cpp`

### **Debug connection issues**
→ Add logging to `src/base/Connection.cpp`

---

## Build System

- **CMake** generates build files from `CMakeLists.txt`
- **vcpkg** manages dependencies (protobuf, libsodium, etc.)
- **Protocol Buffers** generates code from `.proto` files
- **Make/Ninja** performs incremental compilation

Build artifacts go in `build/`:
- `et` - client binary
- `etserver` - server binary
- `etterminal` - terminal process binary
- `et-test` - unit tests
- `*.pb.{h,cc}` - generated protocol buffer code

---

## Testing Structure

`/test/` contains unit tests using Catch2 framework:

- **`ConnectionTest.cpp`** - Tests connection/reconnection
- **`BackedTest.cpp`** - Tests BackedReader/Writer
- **`CryptoHandlerTest.cpp`** - Tests encryption
- **`TerminalTest.cpp`** - Tests terminal handling
- **`JumphostTest.cpp`** - Tests jumphost proxying

Run with: `./build/et-test`

---

## Configuration Files

- **`/etc/et.cfg`** - Server configuration
  ```ini
  [Networking]
  port = 2022
  
  [Debug]
  verbose = 0
  ```

- **`~/.ssh/config`** - SSH configuration (parsed by ET)
  ```
  Host myserver
    HostName 192.168.1.100
    User myuser
    Port 22
    ProxyJump jumphost
  ```

---

## Summary

EternalTerminal is built in three layers:

1. **Base Layer** (`/src/base/`) - Networking primitives
2. **Terminal Layer** (`/src/terminal/`) - ET-specific logic  
3. **Protocol Layer** (`/proto/`) - Wire format definitions

The magic of "reconnection without interruption" comes from:
- **BackedReader/BackedWriter** buffering with sequence numbers
- **ClientConnection** automatic reconnection logic
- **ServerConnection** maintaining client state

Everything else (SSH integration, port forwarding, jumphosts) builds on this foundation!



