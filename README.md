# Forsten POS - releases

Installers only. **No source code lives here**, and none ever should: this repository is public
so that tills can download release assets without carrying a credential.

Each release holds three files:

| File | What it is |
|---|---|
| `update.json` | The update feed. Tills read it through the `latest` alias. |
| `ForstenPOS-Counter-<version>-Setup.exe` | The counter application, for every till. |
| `ForstenPOS-BranchServer-<version>-Setup.exe` | The API, as a Windows Service. One per branch. |

Published by `tools/release.ps1` in the private source repository.

Software by Forsten - support 03000604530.