# EternalTerminal Development Workflow

## Quick Start

### 1. Start the Server (Terminal 1)
```bash
cd /Users/svetlin/workspace/EternalTerminal/build
./etserver --logtostdout --verbose=9
```

### 2. Connect with Client (Terminal 2)
```bash
cd /Users/svetlin/workspace/EternalTerminal/build

# Interactive session
./et localhost

# Run a single command
./et localhost -c "pwd"

# With verbose logging
./et localhost --logtostdout --verbose=9
```

---

## Development Cycle

```bash
# 1. Make code changes
vim src/terminal/TerminalClient.cpp

# 2. Format code (ALWAYS do this before committing)
./format.sh

# 3. Rebuild
cd build
make -j$(nproc)

# 4. Run unit tests
./et-test

# 5. Test specific component
./et-test "ConnectionTest"

# 6. Test live connection
# Terminal 1: ./etserver --logtostdout --verbose=9
# Terminal 2: ./et localhost --logtostdout --verbose=9
```

---

## Common Commands

### Server Management
```bash
# Kill all etserver processes
pkill -9 etserver

# Check if port 2022 is in use
lsof -i :2022

# Run server in background
cd build
./etserver --logtostdout --verbose=1 > /tmp/etserver.log 2>&1 &

# View server logs
tail -f /tmp/etserver.log
```

### Testing
```bash
# Run all tests
cd build && ./et-test

# List all available tests
./et-test --list-tests

# Run specific test
./et-test "BackedTest"
./et-test "ConnectionTest"
./et-test "CryptoHandler"
```

### Building
```bash
# Clean build
cd build
rm -rf *
cmake ../
make -j$(nproc)

# Incremental build
cd build
make -j$(nproc)

# Build with Ninja (faster)
cd build
cmake ../ -G Ninja
ninja
```

---

## Project Structure

```
/src/base/          # Core networking, crypto, connections
├── Connection.cpp           # Base connection logic
├── ClientConnection.cpp     # Client-side connection
├── ServerConnection.cpp     # Server-side connection
├── BackedReader.cpp         # Reliable buffering (read)
├── BackedWriter.cpp         # Reliable buffering (write)
├── CryptoHandler.cpp        # Encryption
└── SocketHandler.cpp        # Socket abstractions

/src/terminal/      # ET client/server implementation
├── TerminalClient.cpp       # et client main logic
├── TerminalServer.cpp       # etserver main logic
├── UserTerminalHandler.cpp  # Terminal process handler
├── SshSetupHandler.cpp      # SSH integration
└── /forwarding/             # Port forwarding logic

/src/htm/           # Terminal multiplexer (htm/htmd)

/proto/             # Protocol Buffer definitions
├── ET.proto                 # Core protocol
└── ETerminal.proto          # Terminal protocol

/test/              # Unit tests
├── ConnectionTest.cpp
├── CryptoHandlerTest.cpp
├── BackedTest.cpp
└── TerminalTest.cpp
```

---

## Before Committing

```bash
# 1. Format code
./format.sh

# 2. Run all tests
cd build && ./et-test

# 3. Test manually with verbose logging
# Terminal 1:
./etserver --logtostdout --verbose=9

# Terminal 2:
./et localhost --logtostdout --verbose=9
```

---

## Debugging

### With GDB (Linux)
```bash
# Debug client
gdb --args ./et localhost --logtostdout --verbose=9

# Debug server
gdb --args ./etserver --logtostdout --verbose=9

# Inside GDB:
(gdb) break TerminalClient.cpp:100
(gdb) run
(gdb) bt          # backtrace
(gdb) print var   # print variable
```

### With LLDB (macOS)
```bash
# Debug client
lldb -- ./et localhost --logtostdout --verbose=9

# Debug server
lldb -- ./etserver --logtostdout --verbose=9

# Inside LLDB:
(lldb) breakpoint set -f TerminalClient.cpp -l 100
(lldb) run
(lldb) bt         # backtrace
(lldb) print var  # print variable
```

### Verbose Logging Levels
- `--verbose=1` - Basic info
- `--verbose=4` - Socket-level details
- `--verbose=9` - Everything (maximum detail)

### Log Files
```bash
# Client logs (when not using --logtostdout)
/tmp/etclient.INFO
/tmp/etclient_err

# Server logs (when not using --logtostdout)
/tmp/etserver.INFO
/tmp/etserver_err

# View logs in real-time
tail -f /tmp/etserver.INFO
tail -f /tmp/etclient.INFO
```

---

## Typical Development Session

```bash
# Start fresh
cd /Users/svetlin/workspace/EternalTerminal
pkill -9 etserver  # Clean up any running servers

# Terminal 1: Run server
cd build
./etserver --logtostdout --verbose=9

# Terminal 2: Development work
vim src/terminal/TerminalClient.cpp

# Make changes, then:
./format.sh
cd build && make -j$(nproc)
./et-test

# Test it live
./et localhost --logtostdout --verbose=9
```

---

## Testing Without SSH

You can test most core functionality without SSH:

```bash
cd build

# Test core components
./et-test "BackedTest"         # Buffering logic
./et-test "ConnectionTest"     # Connection/reconnection
./et-test "CryptoHandler"      # Encryption

# Run all tests
./et-test
```

For full end-to-end testing with SSH:
1. Enable Remote Login in System Settings → General → Sharing
2. Verify: `ssh localhost echo "works"`
3. Then run full ET connection tests

---

## Port Forwarding Testing

### Forward Tunnel (expose server port on client)
```bash
# Terminal 1: Start server with web service on port 8080
./etserver --logtostdout --verbose=9

# Terminal 2: Connect with port forward
./et localhost -t 8080:8080 --logtostdout --verbose=9

# Terminal 3: Test forwarding
curl localhost:8080
```

### Reverse Tunnel (expose client port on server)
```bash
# Terminal 1: Start server
./etserver --logtostdout --verbose=9

# Terminal 2: Connect with reverse tunnel
./et localhost -r 8080:8080 --logtostdout --verbose=9

# Now server can access client's port 8080
```

---

## Adding a New Feature

### 1. Identify Components
- **Client-side only?** → Modify `src/terminal/TerminalClient.cpp`
- **Server-side only?** → Modify `src/terminal/TerminalServer.cpp`
- **Protocol change?** → Update `proto/ET.proto` or `proto/ETerminal.proto`
- **Core networking?** → Modify `src/base/`

### 2. Write Tests First
```bash
# Create test file
vim test/MyFeatureTest.cpp
```

```cpp
#include "TestHeaders.hpp"

TEST_CASE("My feature works", "[myfeature]") {
    // Your test code
    REQUIRE(result == expected);
}
```

### 3. Implement Feature
```bash
# Edit relevant files
vim src/terminal/TerminalClient.cpp

# Format
./format.sh

# Build
cd build && make -j$(nproc)
```

### 4. Test
```bash
# Run your test
./et-test "My feature works"

# Run all tests
./et-test

# Test live
./et localhost --verbose=9
```

---

## Protocol Changes

If you need to modify the protocol:

### 1. Edit Protocol Buffer
```bash
vim proto/ETerminal.proto
```

### 2. CMake Auto-Regenerates
```bash
cd build
make  # Automatically regenerates .pb.cc and .pb.h files
```

### 3. Use in Code
```cpp
#include "ETerminal.pb.h"

et::TerminalBuffer buffer;
buffer.set_buffer("hello");
```

---

## Troubleshooting

### Port Already in Use
```bash
# Check what's using port 2022
lsof -i :2022

# Kill all etserver processes
pkill -9 etserver
```

### SSH Connection Refused
```bash
# Enable Remote Login
# System Settings → General → Sharing → Remote Login

# Test SSH works
ssh localhost echo "works"
```

### etterminal Not Found
```bash
# Verify etterminal is in PATH
ssh localhost "which etterminal"

# If not found, add to ~/.zshenv:
echo 'export PATH="$PATH:/Users/svetlin/workspace/EternalTerminal/build"' >> ~/.zshenv
```

### Build Errors
```bash
# Clean rebuild
cd build
rm -rf *
cmake ../
make -j$(nproc)

# Update submodules
git submodule update --init --recursive
```

---

## Resources

- **Documentation**: `/docs/protocol.md`
- **Docker Setup**: `/docker/README.md`
- **Creating Releases**: `/docs/creating_release.md`
- **GitHub Issues**: https://github.com/MisterTea/EternalTerminal/issues
- **Website**: https://mistertea.github.io/EternalTerminal/

---

## Quick Reference

| Command | Description |
|---------|-------------|
| `./etserver --logtostdout --verbose=9` | Start server with verbose logging |
| `./et localhost` | Connect to localhost |
| `./et localhost -c "cmd"` | Run command and exit |
| `./et-test` | Run all unit tests |
| `./format.sh` | Format all code |
| `make -j$(nproc)` | Build with all CPU cores |
| `pkill -9 etserver` | Kill all etserver processes |
| `lsof -i :2022` | Check port 2022 usage |

---

**Happy coding!** 🚀



