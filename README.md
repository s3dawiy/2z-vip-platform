# 2Z VIP — Cross-Platform Desktop Suite & Cloud Licensing Platform *(Architecture Showcase)*

![Live](https://img.shields.io/badge/Live_Platform-2z--vip.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white)
![OS](https://img.shields.io/badge/Releases-Windows_%7C_macOS_%7C_Linux-E6B85C?style=for-the-badge)
![Security](https://img.shields.io/badge/Crypto-Ed25519_%2B_PBKDF2_Fernet-0F2B48?style=for-the-badge)
![Source](https://img.shields.io/badge/Source_Code-Private_Commercial_IP-334155?style=for-the-badge)

> **Live Website:** [https://2z-vip.vercel.app](https://2z-vip.vercel.app)  
> *Note: Production source code is maintained in a private commercial repository. This repository documents the system architecture, cryptographic release pipeline, and cloud security design.*

## System & Security Architecture (v3.2.4)

```mermaid
flowchart LR
  subgraph Desktop["Cross-Platform Desktop Clients"]
    WIN["Windows Single-File (.exe)"]
    MAC["macOS App Bundle (.dmg)"]
    LNX["Linux Portable (.AppImage)"]
    VAULT["Hardware-Bound Local Vault<br/>PBKDF2 + Fernet v2 Encryption"]
  end

  subgraph Cloud["Zero-Secret Cloud Control Plane (Vercel + Supabase)"]
    API["Vercel Serverless API (/api/client · /api/admin)"]
    SIGN["Ed25519 Asymmetric Release Manifest<br/>SHA-256 Binary Verification"]
    DB[("Supabase PostgreSQL<br/>Strict RLS Lockdown · Quota & Licenses")]
  end

  WIN & MAC & LNX --> VAULT
  WIN & MAC & LNX -- "Signed Client Requests" --> API
  API --> DB
  SIGN -- "Verified Updates (version.json)" --> WIN & MAC & LNX
```

## Key Engineering Highlights
- **Zero-Secret Desktop Architecture:** All licensing, quota checks, and cloud sync flow exclusively through authenticated Vercel serverless endpoints backed by locked-down Supabase Row-Level Security (RLS).
- **Ed25519 Cryptographic Release Signing:** Automated multi-OS build pipeline producing signed `2Z.exe`, `2Z.dmg`, and `2Z.AppImage` packages with SHA-256 integrity checks and public-key verification on the client.
- **Hardware-Bound Local Vault:** Local configuration and license files encrypted via `PBKDF2 + Fernet v2` bound to hardware fingerprints — zero plaintext credentials on disk.
- **Automated Verification:** Covered by modular `pytest` test suites validating lifecycle logic, vault encryption, and cloud dashboard APIs.

---
**Founder & Lead Engineer:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
