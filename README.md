# MiniEDR AMSI PowerShell Defense

> Current focus: Custom AMSI Provider and Native C++ Agent for detecting and blocking suspicious PowerShell behavior.

This repository contains the C++ core of a Windows Mini EDR prototype for PowerShell malware detection and prevention.

## Core Components

| Component | Language | Role |
|---|---|---|
| `AmsiProvider` | C++ DLL | Custom AMSI Provider for inspecting PowerShell script content |
| `AgentConsole` | C++ EXE | Native Agent receiving AMSI telemetry through Named Pipe, applying local detection rules, logging events, and terminating high-confidence malicious processes |

## Key Features

- Custom AMSI Provider for PowerShell script inspection
- Native C++ Agent
- Named Pipe IPC between Provider and Agent
- IOCP-based pipe listener
- Local behavior-based rule engine
- SHA-256 hashing of script content
- Verdict cache with TTL
- Automatic process termination for high-confidence detections
- Detection rules for:
  - PowerShell download-and-execute chains
  - AMSI bypass indicators
  - Credential dumping keywords
  - Defender tampering
  - LOLBin abuse
  - Process injection API patterns
  - Suspicious reflection and dynamic execution

## Safety Notice

This project is for defensive security research and academic purposes only.  
It is designed for Windows lab environments and should not be deployed on production systems.