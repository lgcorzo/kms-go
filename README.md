Maintained fork of [minio/kms-go](https://github.com/minio/kms-go). It applies security patches and maintenance fixes on top of upstream. Part of the [Dark Gravity](https://github.com/lgcorzo/rust_CACD_autonomous_factory) factory. License: AGPL-3.0.

# @lgcorzo/kms-go — Sovereign Cryptographic KMS & KES Go SDKs

[![Go Reference (KMS)](https://pkg.go.dev/badge/github.com/lgcorzo/kms-go/kms.svg)](https://pkg.go.dev/github.com/lgcorzo/kms-go/kms)
[![Go Reference (KES)](https://pkg.go.dev/badge/github.com/lgcorzo/kms-go/kes.svg)](https://pkg.go.dev/github.com/lgcorzo/kms-go/kes)
[![CI Build Status](https://github.com/lgcorzo/kms-go/actions/workflows/go.yml/badge.svg)](https://github.com/lgcorzo/kms-go/actions/workflows/go.yml)
[![License: AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](./LICENSE)

This repository provides Go client primitives for key creation, Data Encryption Key (DEK) derivation, and envelope encryption via MinIO KMS and MinIO KES servers. It is actively maintained as part of the **Sovereign MinIO Ecosystem** under `@lgcorzo`.

---

## SDK Modules & Quickstart

This repository contains two independent Go modules:
- [**`kms-go/kms`**](#kms-sdk): Go SDK for MinIO Key Management Service (KMS).
- [**`kms-go/kes`**](#kes-sdk): Go SDK for Key Encryption Service (KES).

Each module uses its own semantic versioning and can be imported separately.

### KMS SDK

Import the KMS SDK in your Go application:
```sh
$ go get github.com/lgcorzo/kms-go/kms@latest
```

Or add it to your `go.mod` file:
```go
require (
    github.com/lgcorzo/kms-go/kms v0.5.0
)
```

#### Basic KMS Client Example
```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/lgcorzo/kms-go/kms"
)

func main() {
    client, err := kms.NewClient(&kms.Config{
        Endpoints: []string{"https://kms.example.com:7373"},
    })
    if err != nil {
        log.Fatalf("failed to create KMS client: %v", err)
    }

    // Generate a Data Encryption Key (DEK)
    resp, err := client.GenerateKey(context.Background(), "default", &kms.GenerateKeyRequest{
        Name: "my-master-key",
    })
    if err != nil {
        log.Fatalf("failed to generate key: %v", err)
    }

    fmt.Printf("Generated DEK (key version: %d)\n", resp[0].Version)
}
```

---

### KES SDK

Import the KES SDK in your Go application:
```sh
$ go get github.com/lgcorzo/kms-go/kes@latest
```

Or add it to your `go.mod` file:
```go
require (
    github.com/lgcorzo/kms-go/kes v0.3.0
)
```

#### Basic KES Client Example
```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/lgcorzo/kms-go/kes"
)

func main() {
    client := kes.NewClient("https://kes.example.com:7373", nil)

    // Derive a data key via KES
    dek, err := client.GenerateKey(context.Background(), "my-key", nil)
    if err != nil {
        log.Fatalf("failed to derive DEK: %v", err)
    }

    fmt.Printf("Derived DEK length: %d bytes\n", len(dek.Plaintext))
}
```

---

## Dark Gravity Factory Rationale & Sovereign Maintenance

`@lgcorzo/kms-go` plays a critical role within the **Dark Gravity** sovereign AI production infrastructure and automated agent software factory.

### Why Sovereign Maintenance under `@lgcorzo`?

1. **Full Supply-Chain Autonomy**
   - Eliminates reliance on upstream breaking changes, license pivots, or unannounced module deprecations.
   - Guarantees predictable, reproducible builds across enterprise and cloud-native deployments.

2. **Dark Gravity Core Integration**
   - Cryptographic primitives provided by `kms-go` drive automated envelope encryption and key rotation across AI agent pipelines, multi-tenant vector storage, and high-throughput data lakes.
   - Direct integration ensures zero-latency DEK derivation and state encryption in sovereign AI workflows.

3. **Compliance & Security Assurance**
   - Maintained under strict zero-CVE SLAs with continuous automated Go vulnerability scanning (`govulncheck`), static analysis (`golangci-lint`), and security analysis (`CodeQL`).
   - Ensures full compliance with EU AI Act data protection rules, SOC 2 Type II auditability, and ISO 25059 AI lifecycle standards.

4. **100% Ecosystem Interoperability**
   - Seamless compatibility with the `@lgcorzo` Sovereign Storage & Dark Gravity ecosystem (Server, KES, Operator, DirectPV, MC, Console, and SIMD hardware acceleration primitives).

---

<!--DG:ECOSYSTEM-POINTER-->
## Dark Gravity & Sovereign Storage Ecosystem

This repository is an actively maintained component of the **@lgcorzo Sovereign Storage & Dark Gravity Portfolio** (`63` public repositories: `61` active + `2` archived; `22` non-fork + `41` forks, with `lgcorzo/kes` archived `FROZEN_READONLY`).

Rather than duplicating the full multi-repository catalog inside each fork, the canonical, CI-verified repository map and fork governance policy are maintained in one place:
- **Canonical Repository Map**: <https://lgcorzo.github.io/REPOSITORIES.md>
- **Fork Governance & Policy**: <https://lgcorzo.github.io/fork-policy.html>
- **Unified Ecosystem Portal**: <https://lgcorzo.github.io/start-here/>
<!--/DG:ECOSYSTEM-POINTER-->

---

## Sovereign Automated Maintenance CI/CD Pipeline

```
  Upstream MinIO / Security Updates
                  │
                  ▼
   ┌──────────────────────────────┐
   │ Sovereign Sync & Inspection  │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ Automated CI/CD Testing      │
   │  • Multi-OS (Linux/macOS/Win)│
   │  • Go Vulncheck               │
   │  • CodeQL Static Analysis    │
   │  • Golangci-lint             │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ Sovereign @lgcorzo Release   │
   │  • Zero CVE Assurance        │
   │  • Dark Gravity AI Ready     │
   └──────────────────────────────┘
```

---

## License

Use of the KES SDK and KMS SDK is governed by the AGPLv3 license that can be found in the [LICENSE](./LICENSE) file.

---

### Fork Maintenance & Agent Transparency

- **Changes vs. Upstream:** Security dependency updates, CI/CD workflow fixes, and CodeQL remediation are tracked in the [commit history](https://github.com/lgcorzo/kms-go/commits) and [Pull Requests](https://github.com/lgcorzo/kms-go/pulls?q=is%3Apr).
- **Agent Tagging (`[agent]`):** Commits and pull requests generated automatically by agents in the Dark Gravity pipeline are prefixed with `[agent]` to distinguish automated maintenance from manual work.
