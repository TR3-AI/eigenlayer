<p align="center">
  <img src="docs/assets/logo.svg" alt="eigenlayer" width="160">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/status-archive-lightgrey.svg?style=flat-square" alt="Status: archive">
  <img src="https://img.shields.io/badge/type-project%20card-6366f1.svg?style=flat-square" alt="Type: project card">
  <img src="https://img.shields.io/badge/PRs-welcome-ff69b4.svg?style=flat-square" alt="PRs welcome">
</p>

<p align="center">
  <sub>Project card snapshot for <a href="https://eigenlayer.xyz">eigenlayer.xyz</a> — restaking primitives for Ethereum.</sub>
</p>

---

![Hero](docs/assets/hero.svg)

---

> **What this is.** An archived single-file snapshot of the EigenLayer project card from 5drop — kept here as a reference stub.

## Table of Contents

- [Quick Start](#quick-start)
- [What this repo contains](#what-this-repo-contains)
- [Repo layout](#repo-layout)
- [Notes](#notes)
- [License](#license)

## Quick Start

```bash
# Clone the repo
gh repo clone TR3-AI/eigenlayer

# Inspect the project card
cat metadata_2eiqHBYCOxELKE1lM0lYcrQ1nu9.json

# Or pretty-print it
cat metadata_2eiqHBYCOxELKE1lM0lYcrQ1nu9.json | python3 -m json.tool
```

## What this repo contains

This repository holds one file: `metadata_2eiqHBYCOxELKE1lM0lYcrQ1nu9.json`. It is a `5drop` project card — a small JSON envelope that links a project name, website, description, logo, and Twitter handle. The referenced project is **EigenLayer** (`eigenlayer.xyz`), the restaking protocol for Ethereum.

The JSON shape:

```json
{
  "name": "5drop",
  "website": "https://eigenlayer.xyz",
  "description": "I have been in crypto since 2016 as a trader and investor. I see eigenlayer as an innovation for the world to replace the bond market.",
  "logo": "https://storage.googleapis.com/easy-node.appspot.com/eigen_layer/7769346e6738786e77656c3130697769346664713961726674746e6835753679.png",
  "twitter": "https://twitter.com/biteazy"
}
```

The payload is descriptive only — no executable code, no SDK, no scripts. Treat it as a bookmark.

## Repo layout

```
.
├── README.md
├── docs/
│   ├── assets/
│   │   ├── hero.svg
│   │   └── logo.svg
└── metadata_2eiqHBYCOxELKE1lM0lYcrQ1nu9.json
```

## Notes

- **Stub repo.** The repo body is a single static JSON file; this rewrite adds documentation only. No source code, no tests, no install path.
- **Auto-ingested.** The metadata filename (`metadata_2eiqHBYCOxELKE1lM0lYcrQ1nu9.json`) is the form used by `easy-node.appspot.com` / `5drop` when archiving a project card. The prefix `metadata_` plus a hash is the standard convention.
- **Canonical source.** For protocol docs, whitepaper, AVS registry, and restaking contracts, see [eigenlayer.xyz](https://eigenlayer.xyz).
- **Author handle.** The card credits [@biteazy](https://twitter.com/biteazy) as the source of the description.

## License

[MIT](LICENSE). © TR3-AI.