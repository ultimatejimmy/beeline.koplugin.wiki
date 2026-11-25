# Beeline Wiki

Welcome to the Beeline wiki. Beeline is an end-to-end encrypted, zero-trust wireless file transfer plugin and edge relay for KOReader that lets you effortlessly send ebooks and documents from your computer or phone directly to your e-reader.

```mermaid
flowchart LR
    A["Web Browser<br/>(Phone / PC)"] -->|"E2EE Upload<br/>(AES-256-GCM + PBKDF2)"| B["Cloudflare Worker Relay<br/>(Zero-Knowledge Ephemeral Storage)"]
    B -->|"Download & Decrypt<br/>(OpenSSL FFI)"| C["KOReader Device<br/>(E-Reader Inbox)"]
```

<p align="center">
  <img src="img/main-screen.png" alt="Beeline KOReader Main Screen" width="320" />
  &nbsp;&nbsp;
  <img src="img/web-client-paired.png" alt="Beeline Web Client" width="300" />
</p>

## Documentation Index

- [[1.-Installation|1. Installation]] — How to install Beeline via Storefront or manually, platform folder paths, system requirements, and KOReader Dispatcher shortcut actions.
- [[2.-Usage|2. Usage]] — Connecting devices with the embedded QR code, live claiming, browser dropzone workflow, file reception dialogs, e-ink toasts, and non-touch D-pad navigation.
- [[3.-Architecture-and-Security|3. Architecture and Security]] — Cryptographic specifications: zero-knowledge edge relay, AES-256-GCM + PBKDF2 envelopes, device ID derivation, and ephemeral storage.
- [[4.-Troubleshooting|4. Troubleshooting]] — Common symptoms, connection verification, expired pairing codes, battery optimization, and recovery steps.
- [[5.-Settings|5. Settings]] — Detailed guide to the two-tier UI: Main Screen (live QR, code generator, browser count) and Settings Dialog (Relay & Storage, Connection).
- [[6.-Self-Hosting|6. Self-Hosting]] — How to deploy your own private Cloudflare Worker relay and KV/R2 storage with Wrangler and custom domains.
- [[7.-Development-and-Testing|7. Development and Testing]] — Test suites (worker E2E, OpenSSL envelope crypto, WSL runner, toast UI tests, localization) and release automation tooling.
