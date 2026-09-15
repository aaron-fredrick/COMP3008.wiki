# COMP3008 Distributed Computing Wiki

This wiki is a student-friendly textbook for distributed computing, .NET, WPF, WCF, polling, duplex callbacks, and the actual COMP3008 chat implementation.

## Learning path

1. Learn the distributed-systems ideas.
2. Learn how .NET source becomes a running process.
3. Learn WPF and WCF fundamentals.
4. Compare polling with duplex communication.
5. Trace the COMP3008 server, clients, files, tests, and debugging workflows.

## Chapters

- [1. Distributed Computing](1.1-What-is-Distributed-Computing)
- [2. Understanding .NET](2.1-What-is-NET)
- [3. From C# Source Code to a Running Program](3.1-Source-Code)
- [4. Desktop Applications and WPF](4.1-Desktop-Applications)
- [5. WCF and Network Communication](5.1-What-is-WCF)
- [6. Polling and Duplex Communication](6.1-What-is-Polling)
- [7. Understanding the COMP3008 Assignment](7.1-Assignment-Overview)
- [8. COMP3008 Project Architecture](8.1-Solution-Structure)
- [9. Server Technical Breakdown](9.1-Server-Startup)
- [10. Polling Client Technical Breakdown](10.1-Polling-Client-Architecture)
- [11. Duplex Client Technical Breakdown](11.1-Duplex-Client-Architecture)
- [12. WPF Client Technical Breakdown](12.1-MainWindow)
- [13. Concurrency, Threads and Synchronisation](13.1-Process-vs-Thread)
- [14. Files and Data Flow](14.1-File-Sharing-Requirements)
- [15. Testing](15.1-Why-Test-a-Distributed-System)
- [16. Debugging and Troubleshooting](16.1-How-to-Read-This-Project)

## Project at a glance

```mermaid
flowchart LR
	P[Polling WPF client] -->|BasicHttpBinding / HTTP :9000| S[Chat.Server]
	D[Duplex WPF client] <-->|NetTcpBinding / TCP :8081| S
	P --> SH[Chat.Client.Shared]
	D --> SH
	S --> C[Chat.Contracts]
	P --> C
	D --> C
```

The server owns shared chat state. The polling client asks for updates periodically; the duplex client registers a callback and receives server-initiated notifications. File metadata is distributed separately from file bytes.

The wiki combines general theory with verified details from the [main COMP3008 repository](https://github.com/aaron-fredrick/COMP3008). See the repository's [assignment mapping](https://github.com/aaron-fredrick/COMP3008/blob/master/docs/assignment-mapping.md) and [walkthrough](https://github.com/aaron-fredrick/COMP3008/blob/master/docs/walkthrough.md).
