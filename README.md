# Magent MCP (`@magentlab/mcp`)

**Cited clinical calculators and medical code lookup for AI agents via Model Context Protocol (MCP) and x402.**

Magent ([magentlab.com](https://magentlab.com)) exposes **844 deterministic clinical tools** — **842 peer-reviewed clinical calculators** plus **2 medical code lookup tools** covering **ICD-10-CM**, **RxNorm**, and **LOINC**. Every response includes primary-source clinical citations and structured outputs, priced at **$0.005 USDC per call on Base** via [x402](https://www.x402.org) with no subscriptions or API keys.

- **Website:** [magentlab.com](https://magentlab.com)
- **MCP Documentation:** [magentlab.com/docs/mcp](https://magentlab.com/docs/mcp)
- **Full Tool Catalog (844 tools):** [magentlab.com/docs](https://magentlab.com/docs)
- **npm Package:** [`@magentlab/mcp`](https://www.npmjs.com/package/@magentlab/mcp)
- **Official MCP Registry:** `com.magentlab/magent`
- **Glama Connector:** [glama.ai/mcp/connectors/com.magentlab/magent](https://glama.ai/mcp/connectors/com.magentlab/magent)

---

## Quick Start

### Option 1: Remote MCP (Streamable HTTP)

Connect directly to Magent's hosted Streamable HTTP MCP server:

- **Canonical endpoint:** `https://api.magentlab.com/mcp`
- **Main-site alias:** `https://magentlab.com/mcp`

`initialize` and `tools/list` are free and require no account, API key, or wallet. Paid `tools/call` invocations negotiate payment via **x402 v2** (`$0.005` USDC on Base `eip155:8453`).

```json
{
  "mcpServers": {
    "magent": {
      "url": "https://api.magentlab.com/mcp"
    }
  }
}
```

### Option 2: Local Stdio Client (`@magentlab/mcp`)

Use the official npm client [`@magentlab/mcp`](https://www.npmjs.com/package/@magentlab/mcp) in Claude Desktop, Cursor, VS Code, Windsurf, or any stdio MCP host. It handles tool discovery and optional automatic x402 USDC payment signing on Base.

```bash
npx -y @magentlab/mcp
```

#### Claude Desktop / Cursor / Windsurf (`mcpServers`)

```json
{
  "mcpServers": {
    "magent": {
      "command": "npx",
      "args": ["-y", "@magentlab/mcp"],
      "env": {
        "X402_PRIVATE_KEY": "0xYOUR_DEDICATED_LOW_BALANCE_KEY",
        "MAGENT_MAX_USDC_PER_CALL": "0.05"
      }
    }
  }
}
```

> **Note:** `X402_PRIVATE_KEY` is only required when executing paid `tools/call` requests. Omit it for read-only discovery (`initialize`, `tools/list`). Always use a dedicated low-balance wallet funded with Base USDC.

#### Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `X402_PRIVATE_KEY` | Only for paid calls | — | 32-byte hex private key (`0x` + 64 hex) for a dedicated low-balance Base USDC wallet |
| `MAGENT_MAX_USDC_PER_CALL` | No | `0.05` | Safety cap in USDC per call (Magent tool calls cost `$0.005`) |
| `MAGENT_PAY_TO` | No | `0x836Be278f1739fB4308091cD1852F7971Bc19Ee2` | Expected Magent payment receiver address |

---

## What's Included (844 Tools)

- **842 Clinical Calculators** across nephrology, cardiology, hepatology, critical care, emergency medicine, hematology, oncology, endocrinology, pulmonology, and pediatrics — each with structured JSON Schema inputs, typed examples, and primary-source citations.
- **2 Medical Code Lookup Tools** for **ICD-10-CM**, **RxNorm**, and **LOINC**.

### Popular Calculator Docs

- [eGFR (CKD-EPI 2021)](https://magentlab.com/docs/egfr)
- [Creatinine Clearance (Cockcroft-Gault)](https://magentlab.com/docs/crcl)
- [CHA₂DS₂-VASc Score](https://magentlab.com/docs/cha2ds2-vasc)
- [FIB-4 Index](https://magentlab.com/docs/fib4)
- [MELD-Na Score](https://magentlab.com/docs/meld-na)
- [Body Surface Area (BSA)](https://magentlab.com/docs/bsa)
- [Browse all 844 tools →](https://magentlab.com/docs)

---

## Discovery & Machine-Readable Endpoints

| Endpoint | Purpose |
| --- | --- |
| `https://magentlab.com/.well-known/mcp.json` | MCP discovery document |
| `https://api.magentlab.com/mcp/server-card` | MCP Server Card (`v1`) |
| `https://api.magentlab.com/.well-known/x402` | x402 v2 payment & route discovery |
| `https://api.magentlab.com/openapi.json` | Full OpenAPI specification |
| `https://magentlab.com/llms.txt` | LLM-friendly site & API overview |

---

## Pricing & Payment

- **Price:** `$0.005` (`5000` micro-USDC) per paid tool call
- **Protocol:** x402 v2 (`exact` scheme, HTTP `402 Payment Required`)
- **Network & Asset:** Base (`eip155:8453`), USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Free Operations:** `initialize`, `tools/list`, documentation pages, and all discovery endpoints

---

## About This Repository

This public repository hosts the official MCP metadata (`server.json`), client configuration examples, and integration documentation for **Magent** (`@magentlab/mcp` / `magentlab.com`).

## Disclaimer

Magent is **not a medical device** and does not provide medical advice, diagnosis, or dosing recommendations. It is a deterministic reference and calculation tool for software workflows and does not replace a licensed clinician.

## Contact

- Website: [https://magentlab.com](https://magentlab.com)
- Support: `michael@magentlab.com`
