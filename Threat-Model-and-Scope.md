# Threat Model and Scope (DRAFT)

> **[!] UNDER CONSTRUCTION / NOT FINAL**

### Current Scope
AUR package installation on Arch Linux.

### In-Scope Threats
- **Outbound Network Exfiltration:** Blocking attempts to send stolen data to external servers.
- **Filesystem Tampering:** Preventing malicious scripts from modifying system files outside the build scope.
- **Secret Theft:** Protecting SSH keys, cloud credentials, and sensitive environment variables.
- **Child-process Escape:** Ensuring that sub-shells or helper scripts cannot bypass the sandbox.

### Out-of-Scope Threats
- Compromised kernels or firmware.
- Physical access to the machine.
- General system hardening (this is a transient tool).
- Systems that are already compromised at the root level.
