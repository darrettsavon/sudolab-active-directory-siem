# SudoLab — Stage 10: Centralized Security Logging and Splunk Integration

**Completion date:** December 30, 2026  
**Status:** Complete — ingestion verified from both Windows hosts  
**Environment:** Isolated VirtualBox training lab

## Objective

Integrate Active Directory authentication auditing and workstation telemetry with a centralized Security Information and Event Management (SIEM) platform. Verify actual events at the receiving index rather than relying on service health alone.

## Architecture

| Component | Host | IPv4 | Function |
|---|---|---|---|
| Splunk Enterprise 10.6.1.1 | Ubuntu-Splunk / splunk | 192.168.10.10 | Indexer and search interface |
| Windows Server 2022 | SUDODC01 | 192.168.10.5 | Domain controller, Security event source |
| Windows 10 | Target-PC | 192.168.10.100 | Domain workstation; Windows event logs and Sysmon |

The forwarders send to TCP 9997 on the Ubuntu server; Splunk Web is on TCP 8000. Both Windows sources write to the `endpoint` index.

## Implementation and troubleshooting

1. Verified the Ubuntu server address and Splunk process. Enabled receiver port 9997 and confirmed both 8000 and 9997 were listening.
2. From Target-PC, confirmed TCP reachability to both ports and the running SplunkForwarder service. Inspected effective forwarding and inputs using `btool`. An initial search returned zero events; subsequently validated ingestion in the `endpoint` index. The exact cause of the initial zero-event result is not confirmed.
3. Downloaded the matching 64-bit Splunk Universal Forwarder 10.6.1.1 installer on SUDODC01. Initial PowerShell download failed with a remote transport connection error; premature launch produced an invalid installer message. A subsequent curl attempt omitted the URL. The corrected curl command completed a 368 MB download; Authenticode validation returned `Valid`.
4. Installed the forwarder on SUDODC01 and verified the `SplunkForwarder` service reported `Running`. The recommended lab installer selections used Local System on the domain controller and the receiving indexer `192.168.10.10:9997`; exact service identity and output configuration were not independently enumerated on the domain controller.
5. Created the local `inputs.conf` file under `C:\Program Files\SplunkUniversalForwarder\etc\system\local` and configured Security event collection:

```ini
[WinEventLog://Security]
disabled = 0
index = endpoint
```

6. Restarted the forwarder. PowerShell displayed transient warnings while waiting for the service to start, but returned to its prompt. Verified actual Security event ingestion from SUDODC01 afterward.

## End-to-end validation

Splunk search, time range **Last 24 hours**:

```spl
index=endpoint | stats count by host source sourcetype
```

| Host | Source | Count |
|---|---|---:|
| SUDODC01 | WinEventLog:Security | 863 |
| Target-PC | WinEventLog:Application | 4 |
| Target-PC | WinEventLog:Security | 37 |
| Target-PC | XmlWinEventLog:Microsoft-Windows-Sysmon/Operational | 82 |
| **Total** | | **986** |

Counts are a point-in-time observation, not a benchmark or proof that every event is collected. This confirms that both hosts were represented in the same index and that the domain controller's native Security events reached the SIEM. Sysmon telemetry was verified on Target-PC only.

## Evidence (saved screenshots)

- Receiver listening on ports 8000 and 9997: `image(20261230-191846).webp`
- Workstation connectivity and service: `image(20261230-193549).webp`
- Workstation effective forwarder configuration: `image(20261230-195458).webp`
- Initial workstation ingestion: `image(20261230-200222).webp`
- Completed signed installer download: `image(20261230-211515).webp`
- Domain controller service running: `image(20261230-212725).webp`
- Domain controller input configuration: `image(20261230-213550).webp`
- Forwarder restart: `image(20261230-213847).webp`
- Successful combined ingestion of 986 events: `image(20261230-214717).webp`

## Security considerations and limitations

- This lab uses a private NAT network; transport encryption and certificate validation for forwarding have not been independently verified or configured as a separate production hardening exercise.
- Local System is a highly privileged service identity; use the minimum necessary privileges where practical in production.
- Web access uses HTTP in the lab; production systems should use HTTPS and secure credential management.
- Stage 10 verifies ingest, not detection accuracy, retention, access control, or event completeness.

## Skills demonstrated

SIEM deployment and configuration, network connectivity testing, Windows services, event log monitoring, PowerShell troubleshooting, installer signature validation, troubleshooting effective Splunk inputs/outputs, and SPL aggregation for evidence-based verification.

## Vendor references

- [Splunk: Install a Windows universal forwarder](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.6/install-the-universal-forwarder/install-a-windows-universal-forwarder)
- [Splunk: Monitor Windows event log data](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise)

## Next stage

Stage 11 — controlled incident investigation: generate and identify authentication failures and an account lockout for a dedicated non-privileged test account; correlate evidence in Splunk and verify recovery.
