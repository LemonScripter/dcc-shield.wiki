# Hardened Architecture (DRAFT)

> **[!] UNDER CONSTRUCTION / NOT FINAL**

`dcc-shield` implements a multi-layer isolation model to enforce causal boundaries during the AUR build process.

### Isolation Layers

#### 1. Filesystem Layer
Mediated by the Linux **Landlock LSM**. It restricts the build process to a minimal set of required paths:
- **Read-Execute:** `/usr`, `/lib`, `/bin`, `/etc`
- **Read-Write:** `/tmp`, and the current build directory (`.`)

#### 2. Network Layer
Provides a complete network blackout.
- **Primary:** Native Landlock network restrictions (Kernel 6.7+).
- **Fallback:** Isolated Network Namespaces (`CLONE_NEWNET`) for older kernels.

#### 3. Secrets Layer
Explicit allowlist-based environment scrubbing. Non-essential variables (e.g., cloud credentials, private keys) are stripped before the build command is executed.

#### 4. Process Layer
Ensures that all child processes spawned by the AUR helper or build script inherit the same security constraints.
