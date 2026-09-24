# Beeline Wiki

Welcome to the Beeline wiki. Beeline is an end-to-end encrypted, zero-trust wireless file transfer plugin and edge relay for KOReader that lets you effortlessly send ebooks, documents, and library loan tokens (`.acsm`) from your computer or phone directly to your e-reader.

```
┌──────────────────────┐        E2EE Upload        ┌───────────────────────────┐
│ Browser (Phone / PC) ├──────────────────────────►│  Cloudflare Worker Relay  │
└──────────────────────┘                           │  (Zero-Knowledge Storage) │
                                                   └─────────────┬─────────────┘
┌──────────────────────┐   Download & Decrypt (OpenSSL)          │
│   KOReader Device    │◄────────────────────────────────────────┘
└──────────────────────┘
```

## Documentation Index

- [[1.-Installation|1. Installation]] — How to install Beeline via Storefront or manually, platform folder paths, requirements, and KOReader Dispatcher actions.
- [[2.-Usage|2. Usage]] — Connecting devices, scanning QR codes, the browser dropzone workflow, file reception dialogs, and non-touch device navigation.
- [[3.-File-Transfers-and-Formats|3. File Transfers and Formats]] — Supported file types (EPUB, PDF, ACSM, MOBI, CBZ, etc.), OverDrive & Libby loan token fulfillment, and collision-free inbox organization.
- [[4.-Architecture-and-Security|4. Architecture and Security]] — Cryptographic specifications: zero-knowledge relay, client-side AES-256-GCM + PBKDF2 encryption, device ID derivation, and ephemeral storage.
- [[5.-Troubleshooting|5. Troubleshooting]] — Common symptoms, connectivity checks, expired pairing codes, SSL issues, and how to fix them.
- [[6.-Settings|6. Settings]] — Detailed guide to the Beeline Settings Card: Device Pairing, QR Code modal, unpairing devices, Worker URL endpoint testing, destination folder picker, auto-check on Wi-Fi, and 30s background sync.
- [[7.-Self-Hosting|7. Self-Hosting]] — How to deploy your own private Cloudflare Worker relay and KV/R2 storage with Wrangler and custom domains.
- [[8.-Development-and-Testing|8. Development and Testing]] — Repository layout, running the end-to-end Node.js test suite, testing OpenSSL FFI decryption under LuaJIT/WSL, and running Lua AST syntax validation.
