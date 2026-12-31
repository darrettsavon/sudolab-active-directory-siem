# GitHub publishing and interview notes

The package is organized as a repository root. It has not been published or pushed.

## Publish when ready

1. Extract the ZIP to a new folder.
2. Create a GitHub repository such as `sudolab-active-directory-siem`.
3. Review all screenshots, account names, and technical identifiers before public upload.
4. Upload the folder contents (including README.md, docs/ and evidence/) into the repository root. GitHub will render the Markdown and Mermaid diagram.
5. Set the repository description to: Active Directory security home lab with Group Policy hardening, Windows/Sysmon telemetry, Splunk SIEM integration, and a simulated account lockout investigation.
6. Add the repository link to your technology portfolio and résumé after confirming the public page renders.

## Suggested résumé bullets

- Built an Active Directory home lab with Windows Server, a domain-joined Windows endpoint, group-based access management and verified password, inactivity-lock and authentication-audit policies.
- Configured Splunk Universal Forwarders, Windows Security logging and Sysmon telemetry; validated 986 indexed events across two Windows hosts.
- Investigated a simulated account lockout using Windows Security Event ID 4740, verified account recovery, and located 68 historical account-related events in Splunk.

## Interview example (STAR)

**Situation:** My lab's central auditing policy appeared applied, yet the actual Windows audit subcategories remained disabled.

**Task:** Restore authentication telemetry without weakening other security controls.

**Action:** I compared the policy's applied scope, advanced audit override, SYSVOL configuration, processing logs and directory metadata. After backing up the GPO, I restored the missing auditing extension and refreshed the policy. I then verified the intended settings on both Windows machines.

**Result:** Six audit subcategories became effective on both endpoints. I later verified centralized ingestion in Splunk and investigated a controlled account lockout. The exercise taught me to separate configuration success, effective policy, local event generation and centralized search results.

In interviews, clarify that these were independent lab exercises and not production work. The 986 and 68 counts are two observed search snapshots, not detection rates or attack counts. No automatic Splunk alert was deployed.
