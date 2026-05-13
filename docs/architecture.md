\# Architecture



```text

PowerShell

&#x20;  ↓

Custom AMSI Provider DLL

&#x20;  ↓

Script extraction / decoding / local pre-check

&#x20;  ↓

Named Pipe IPC

&#x20;  ↓

Native C++ Agent

&#x20;  ↓

Rule Engine / Verdict Cache / Logging

&#x20;  ↓

Terminate Process / Forward Telemetry

