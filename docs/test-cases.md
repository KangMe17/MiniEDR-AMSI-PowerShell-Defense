\# Test Cases



| ID | Category | Test Input | Expected Verdict | Rule |

|---|---|---|---|---|

| TC-01 | Benign | `"AMSI\_SMOKE\_TEST"` | ALLOW | N/A |

| TC-02 | Dynamic Execution | `iex "Write-Host AMSI\_TEST"` | ALERT | DL-002 |

| TC-03 | Downloader | `(New-Object Net.WebClient).DownloadString(...)` | ALERT | DL-001 |

| TC-04 | Download + Execute | `iex (New-Object Net.WebClient).DownloadString(...)` | TERMINATE | DL-EXEC-001 |

| TC-05 | Credential Dumping | `"Invoke-Mimikatz"` | TERMINATE | CRED-001 |

| TC-06 | AMSI Bypass | `AmsiUtils` indicator | TERMINATE | EVASION-001 |

| TC-07 | Defender Tampering | `Set-MpPreference -DisableRealtimeMonitoring` | TERMINATE | EVASION-002 |

| TC-08 | Reflection | `\[Reflection.Assembly]::Load(...)` | ALERT | EVASION-006 |

| TC-09 | LOLBin Abuse | `certutil -urlcache ...` | TERMINATE | LOLBIN-001 |

| TC-10 | Process Injection | `VirtualAllocEx + WriteProcessMemory` | TERMINATE | INJECT-001 |



\## Regression Notes



\- Microsoft PowerShell help links should not trigger downloader alerts.

\- Reflection-only behavior should alert but not terminate.

\- Download-only behavior should alert.

\- Download + dynamic execution should terminate.

