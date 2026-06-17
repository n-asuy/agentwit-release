# AgentWit CLI release mirror

Public download mirror for the AgentWit CLI (`agentwit`). Prebuilt binaries are
published here as GitHub Releases by the private repo's release pipeline.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/n-asuy/agentwit-release/main/install.sh | bash
agentwit auth login
```

Pin a version with `AGENTWIT_VERSION=v0.0.1`; force an install dir with
`AGENTWIT_BIN_DIR=$HOME/bin`.
