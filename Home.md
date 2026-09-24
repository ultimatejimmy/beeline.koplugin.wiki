# Beeline Wiki

Welcome to the Beeline wiki. Beeline is an end-to-end encrypted, zero-trust wireless file transfer plugin and edge relay for KOReader that lets you effortlessly send ebooks, documents, and library loan tokens (`.acsm`) from your computer or phone directly to your e-reader.

```mermaid
flowchart LR
    A["Web Browser<br/>(Phone / PC)"] -->|"E2EE Upload"| B["Cloudflare Worker Relay<br/>(Zero-Knowledge Storage)"]
    B -->|"Download & Decrypt"| C["KOReader Device<br/>(OpenSSL FFI)"]
```

## Documentation Index

- [[1.-Installation|1. Installation]] — How to install Beeline via Storefront or manually, platform folder paths, requirements, and KOReader Dispatcher actions.
- [[2.-Usage|2. Usage]] — Connecting devices, scanning QR codes, browser drag-and-drop workflow, file reception dialogs, and non-touch device navigation.
- [[3.-Architecture-and-Security|3. Architecture and Security]] — Cryptographic specifications: zero-knowledge relay, client-side AES-256-GCM + PBKDF2 encryption, device ID derivation, and ephemeral storage.
- [[4.-Troubleshooting|4. Troubleshooting]] — Common symptoms, connectivity checks, expired pairing codes, SSL issues, and how to fix them.
- [[5.-Settings|5. Settings]] — Detailed guide to the Beeline Settings Card: Device Pairing, QR Code modal, unpairing devices, Worker URL endpoint testing, destination folder picker, auto-check on Wi-Fi, and 30s background sync.
- [[6.-Self-Hosting|6. Self-Hosting]] — How to deploy your own private Cloudflare Worker relay and KV/R2 storage with Wrangler and custom domains.
- [[7.-Development-and-Testing|7. Development and Testing]] — Repository layout, running the end-to-end Node.js test suite, testing OpenSSL FFI decryption under LuaJIT/WSL, and running Lua AST syntax validation.
