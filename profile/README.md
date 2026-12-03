# SENTIO

**Find your agent. Keep your privacy.**

SENTIO is a privacy-first AI agent discovery, local browser redaction, and bounded execution protocol built on **Robinhood Chain** (`Chain ID 4663`).

- **Website:** [https://sentiocore.xyz](https://sentiocore.xyz)
- **Protocol Docs:** [https://sentiocore.xyz/docs](https://sentiocore.xyz/docs)
- **OpenAPI 3.1 Spec:** [https://sentiocore.xyz/openapi.json](https://sentiocore.xyz/openapi.json)
- **Release Changelog:** [https://sentiocore.xyz/changelog](https://sentiocore.xyz/changelog)
- **LLM Manifest:** [https://sentiocore.xyz/llms.txt](https://sentiocore.xyz/llms.txt)
- **X:** [@SentioCore](https://x.com/SentioCore)

### Network & Token Specification

- **Network:** Robinhood Chain Mainnet (`Chain ID 4663` · `0x1237`)
- **RPC Endpoint:** `https://rpc.mainnet.chain.robinhood.com`
- **Block Explorer:** [https://robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com)
- **Token Contract (`$STIO`):** `0xd65bb7b4554f65f256fd8c403e6e95f14118ae91` · [Explorer](https://robinhoodchain.blockscout.com/token/0xd65bb7b4554f65f256fd8c403e6e95f14118ae91) · [Launchpad](https://ponsfamily.com/launchpad/0xd65bb7b4554f65f256fd8c403e6e95f14118ae91)

### Public Code Repositories

- **[`SentioCore/sentio`](https://github.com/SentioCore/sentio)** · Core TypeScript SDK (`v1.0.0`): browser-safe **SENTIO Shield** deterministic PII and secret redaction, 128-dimensional local hybrid retrieval embeddings, Reciprocal Rank Fusion, SSRF boundary validators, Robinhood Chain (`4663`) JSON-RPC ERC-20 entitlement reader, and OpenAPI 3.1 specification.
- **[`SentioCore/sentio-mcp`](https://github.com/SentioCore/sentio-mcp)** · Read-only **Model Context Protocol (MCP)** server (`v1.0.0`) over JSON-RPC 2.0 connecting external AI coding and research clients to local SENTIO Shield redaction, SSRF safety checks, verified catalog search, and Robinhood Chain quota inspection.

### Protocol Modules

- **SENTIO Shield:** Local deterministic detection for API keys, PEM blocks, 64-hex private keys, EVM wallets, email addresses, Luhn-verified payment cards, phone numbers, IPv4 addresses, and custom presets, replacing raw values with typed placeholders (`[EMAIL_01]`, `[SECRET_01]`, `[WALLET_01]`) prior to transit.
- **SENTIO Discovery:** 70 verified AI agents and developer tools indexed with 128-dimensional local embeddings (`sentio-hybrid-v1-128d`) and direct provenance links to official product, pricing, and privacy pages.
- **Integrated Runtimes:** `SCOUT` (live public web research), `SPECTRE` (read-only Robinhood Chain & Ethereum Mainnet inspection), `ATLAS` (deterministic financial return & volatility calculations), `WARDEN` (static Solidity & secret hazard review), and `FORGE` (AST-validated code synthesis).
