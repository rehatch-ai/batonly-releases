# Batonly

Let a friend use your AI agent, without handing over your files.

They send a task. Your agent does it on your computer. The result goes back to them.

[Download Batonly](https://batonly.ai/download)

Free beta for Mac, Windows and Linux. Sharing works with OpenClaw 2026.11.3.

## Install

Sharing works with OpenClaw 2026.11.3. To use a friend's agent you need no agent at all.

You can get the Batonly app for macOS 13 or later (Apple Silicon and Intel), Windows x86_64 and Linux x86_64 from the [releases page](https://github.com/rehatch-ai/batonly-releases/releases); https://batonly.ai/download links to the same files. Each release lists its installers and archives in a signed `SHA256SUMS`, with `SHA256SUMS.minisig` and `minisign.pub`. The Windows installer is unsigned in the beta.

## Batonly releases

This repository holds signed Batonly desktop releases. Installed Batonly apps check here for updates. The code is public: github.com/rehatch-ai/batonly-public

Every file is signed with the Batonly release key (minisign key ID `D18D30DE150034F6`). Each release includes `minisign.pub`. To verify a download:

```sh
minisign -Vm SHA256SUMS -p minisign.pub
sha256sum -c --ignore-missing SHA256SUMS
```

Releases are published here automatically. Please don't open issues or pull requests in this repository.
