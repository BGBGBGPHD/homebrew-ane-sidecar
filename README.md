# homebrew-ane-sidecar

Official Homebrew tap for [`ane-sidecar`](https://github.com/BGBGBGPHD/ane-sidecar), the zero-GPU Apple Neural Engine retrieval, reranking, and cross-agent memory daemon for coding agents.

## Install (Apple Silicon macOS)

```bash
brew tap BGBGBGPHD/ane-sidecar
brew install ane-sidecar
```

## Quickstart

```bash
cd /path/to/your/project
ane-sidecar up --open
ane-sidecar install-mcp --client all --workspace .
```
