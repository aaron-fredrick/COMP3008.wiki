# 1.1 What is Distributed Computing?

## What it is

Distributed computing is a field of computer science that studies systems where components located on different networked computers communicate and coordinate their actions by passing messages. The components work together to achieve a common goal, but they do not share a single memory space or clock.

## Why it exists

Distributed systems exist to solve problems that single computers cannot handle efficiently:

- **Scale**: Handle more users, data, or computation than one machine can support
- **Reliability**: If one component fails, others can continue operating
- **Geography**: Serve users in different locations with lower latency
- **Resource sharing**: Allow multiple users or applications to share expensive resources
- **Modularity**: Separate concerns into independent, maintainable services

## What problem it solves

Before distributed computing, applications ran on a single machine. This created limitations:

- A single point of failure could take down the entire system
- Adding more users meant upgrading the entire machine
- Geographic distance caused high latency for remote users
- All components had to be deployed together

Distributed computing addresses these by spreading work across multiple machines while providing mechanisms for them to communicate and stay synchronized.

## How it works

In a distributed system, components:

1. **Run in separate processes** on different machines
2. **Communicate over a network** using messages (not direct function calls)
3. **Do not share memory** - each has its own address space
4. **Have independent clocks** - time synchronization is a challenge
5. **Must handle failures** - network partitions, crashes, timeouts

The key insight is that a remote call is fundamentally different from a local call:

```text
Local call:
    Function call
        ↓
    Same address space
        ↓
    Immediate result
        ↓
    (or immediate exception)

Remote call:
    Serialize request
        ↓
    Network transmission
        ↓
    Deserialize on server
        ↓
    Execute
        ↓
    Serialize response
        ↓
    Network transmission
        ↓
    Deserialize on client
        ↓
    Result (or timeout, or network error)
```

## How it relates to other concepts

Distributed computing connects to:

- **Networking**: TCP/IP, HTTP, protocols for message transmission
- **Concurrency**: Multiple operations happening simultaneously across machines
- **Synchronization**: Keeping state consistent across components
- **Fault tolerance**: Detecting and handling failures gracefully
- **Serialization**: Converting objects to network-transmissible formats

## How it appears in this project

COMP3008 is a distributed system with:

- **Server process**: `Chat.Server` - holds authoritative state
- **Client processes**: `Chat.Client.Polling` and `Chat.Client.Duplex` - separate WPF applications
- **Network communication**: WCF over HTTP (BasicHttpBinding) and TCP (NetTcpBinding)
- **Message passing**: Service contracts define the communication interface
- **No shared memory**: Clients and server communicate only through WCF calls

The architecture is:

```mermaid
flowchart TB
    Server[Chat.Server Process]
    Polling[Polling Client Process]
    Duplex[Duplex Client Process]
    
    Polling -->|HTTP WCF| Server
    Duplex -->|TCP WCF| Server
    
    Server -. no direct client-to-client .- Polling
    Server -. no direct client-to-client .- Duplex
```

Clients never communicate directly with each other. All traffic passes through the server, making it a classic client-server distributed system.

## Concrete example

When a user sends a message in COMP3008:

1. **Polling client**: User types message → WPF UI → WCF call over HTTP → Server processes → Response → Client updates UI
2. **Duplex client**: User types message → WPF UI → WCF call over TCP → Server processes → Server invokes callback → Client receives push → UI updates

The message crosses process boundaries, is serialized, transmitted over a network, and deserialized. If the network fails, the call times out and must be handled.

## Common misconceptions

- **"A remote call is just a slow local call"**: False - remote calls can fail in ways local calls cannot (network partitions, timeouts, serialization errors)
- **"Distributed systems are just multiple programs"**: False - the key is that they coordinate to achieve a common goal despite not sharing memory
- **"If it works on my machine, it will work distributed"**: False - network behavior, timing, and partial failures introduce new failure modes
- **"More distributed is always better"**: False - distribution adds complexity; use it when there's a clear benefit

## Where this appears in COMP3008

- `src/Chat.Server/Hosting/ChatServiceHost.cs` - Server hosting and endpoint configuration
- `src/Chat.Contracts/ServiceContracts/IChatService.cs` - Service contract defining the communication interface
- `src/Chat.Contracts/ServiceContracts/IDuplexChatService.cs` - Duplex service contract
- `src/Chat.Client.Polling/Services/ChatServiceClient.cs` - Polling client WCF proxy
- `src/Chat.Client.Duplex/Services/DuplexServiceClient.cs` - Duplex client WCF proxy

The entire architecture is built around distributed communication principles, with explicit contracts, bindings, and endpoints defining how processes communicate.
