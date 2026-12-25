# Exocortex SPIR-V & Vulkan CFG Audit Action

Automated GitHub Action that validates compiled **SPIR-V (`.spv`)** shaders and **Android `.apk` / `.zip`** packages against Vulkan 1.3/1.4 and structured Control Flow Graph (CFG) rules using a memory-safety hardened Khronos `spirv-val` backend.

## Features
- Validates standalone `.spv` modules or extracts all embedded shaders from `.apk` / `.zip` builds.
- Uploads native **SARIF 2.1.0** findings directly to **GitHub Security -> Code Scanning**.
- Posts a compact Markdown diagnostic summary table on Pull Requests.
- Fails CI deterministically (exit code `4`) when invalid shaders are detected.

## Usage
```yaml
name: SPIR-V Vulkan CFG Audit

on:
  pull_request:
    paths:
      - "**/*.spv"
      - "**/*.apk"

permissions:
  contents: read
  security-events: write
  pull-requests: write

jobs:
  spirv-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: ocean244/exocortex-spirv-action@v1
        with:
          api-url: ${{ secrets.EXOCORTEX_SPIRV_URL }}
          api-key: ${{ secrets.EXOCORTEX_SPIRV_API_KEY }}
          artifact-path: build/app-release.apk
          target-env: vulkan1.3
          fail-on-invalid: "true"
          upload-sarif: "true"
          comment-pr: "true"
```

## Inputs
| Input | Required | Default | Description |
|---|---|---|---|
| `api-url` | Yes | - | HTTPS base URL of the Exocortex SPIR-V SaaS Gateway |
| `api-key` | Yes | - | Issued API key stored in GitHub repository secrets |
| `artifact-path` | Yes | - | Path to `.spv`, `.apk`, or `.zip` artifact |
| `target-env` | No | `vulkan1.3` | Target SPIR-V/Vulkan validation environment |
| `fail-on-invalid` | No | `true` | Fail job when any invalid shader is found |
| `upload-sarif` | No | `true` | Upload SARIF 2.1.0 to GitHub Code Scanning |
| `comment-pr` | No | `true` | Post Markdown diagnostic summary on Pull Requests |
