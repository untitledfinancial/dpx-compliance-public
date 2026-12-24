# DPX Compliance Oracle

[![Live](https://img.shields.io/badge/live-compliance.untitledfinancial.com-brightgreen)](https://compliance.untitledfinancial.com)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

**Built by Victoria Lee Case** — founder, creator, and sole technical builder of DPX and Untitled_ LuxPerpetua Technologies, Inc.

**Live:** `https://compliance.untitledfinancial.com`  
**License:** BSD 3-Clause — © 2024-2026 Victoria Case / Untitled_ LuxPerpetua Technologies, Inc.

---

## What it does

The DPX Compliance Oracle runs three compliance layers before every institutional payment:

**Verification of Payee (VoP)** — answers the question: *"Is the wallet I'm sending to actually owned by the entity I think it is?"* This is the same fraud-prevention mechanism SEPA mandated for bank transfers in October 2025, extended to digital asset payments under FATF Recommendation 16 (June 2025). Every check resolves automatically — no human review queue, no blocked payments for ambiguity.

**ESG Entity Scoring** — produces 0–100 ESG scores per entity across Environmental (E), Social (S), and Governance (G) pillars. Scores drive a settlement fee surcharge tier applied automatically on every payment. Coverage spans 190+ countries, sourced from authoritative regulatory and governmental datasets. All sources fall back gracefully — scores always return, payments never block.

**AML Adaptive Oracle** — a self-calibrating, multi-layer behavioural risk engine that screens for sanctions exposure, behavioural anomalies, on-chain risk signals, and counterparty network risk before every payment. Signal weights adjust autonomously over time based on observed performance — no human involvement required. Includes an AI reasoning layer for elevated-risk decisions.

---

## Part of the DPX product suite

| Service | Domain | Role |
|---------|--------|------|
| [Stability Oracle](https://github.com/untitledfinancial/dpx-stability-oracle) | `stability.untitledfinancial.com` | FX rates · peg defense signals |
| [ESG Oracle](https://github.com/untitledfinancial/dpx-esg-oracle) | `esg.untitledfinancial.com` | ESG scores → settlement fees |
| **Compliance Oracle** | `compliance.untitledfinancial.com` | VoP · FATF R16 · AML |
| [DPX MCP Server](https://github.com/untitledfinancial/dpx-mcp) | `mcp.untitledfinancial.com` | 113 MCP tools for AI agents |
| [Intelligence API](https://github.com/untitledfinancial/dpx-intelligence-api) | `intelligence.untitledfinancial.com` | Pay-per-call intelligence endpoints |

The Compliance Oracle is called automatically on every payment processed through the DPX settlement rail. Institutions do not need to integrate it directly.

---

## API

**Base URL:** `https://compliance.untitledfinancial.com`

### `POST /vop/verify` — Verification of Payee

Payment: **$0.075 USDC** via [x402](https://x402.org) on Base mainnet.

**Request:**
```json
{
  "walletAddress": "0xabc...",
  "submittedName": "Deutsche Bank AG",
  "submittedLei":  "7LTWFZYICNSX8D621K86",
  "settlementId":  "dpx-txn-001"
}
```

**Response:**
```json
{
  "requestId":        "550e8400-e29b-41d4-a716-446655440000",
  "result":           "LEI_MATCH",
  "proceedSafe":      true,
  "score":            100,
  "resolvedBy":       "LEI_EXACT_MATCH",
  "registeredName":   "Deutsche Bank Aktiengesellschaft",
  "registeredLei":    "7LTWFZYICNSX8D621K86",
  "leiStatus":        "ACTIVE",
  "message":          "LEI verified and active. Identity confirmed.",
  "attestation": {
    "fatfR16Compliant": true,
    "regulatoryNote":   "FATF R16 VoP satisfied via verified LEI exact match."
  }
}
```

### `GET /vop/lookup/:wallet` — Entity lookup

Free. Returns the registered entity for a wallet address.

### `GET /vop/history/:wallet` — Audit history

Free. Returns the last 50 VoP checks for a wallet.

### `POST /register` — Register a wallet

Bearer-authenticated. Verifies the LEI before registering.

```json
{
  "walletAddress": "0xabc...",
  "lei":           "7LTWFZYICNSX8D621K86",
  "legalName":     "Deutsche Bank AG",
  "aliases":       ["Deutsche Bank", "DB"]
}
```

### `DELETE /register/:wallet` — Deactivate

Bearer-authenticated.

### `GET /lei/:lei` — LEI lookup

Returns LEI data and all registered wallets for a given LEI.

### ESG routes

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/esg/score/:lei` | ESG score for an entity by LEI |
| `GET` | `/esg/score/wallet/:wallet` | ESG score by wallet address (resolved via entity registry) |

**`GET /esg/score/:lei` — example response:**
```json
{
  "lei":           "635400HRQKQZJHKH3GA8",
  "entityName":    "Apple Inc",
  "composite":     83,
  "environmental": 80,
  "social":        85,
  "governance":    90,
  "feeTier":       "GOOD",
  "feeSurcharge":  0.001,
  "coverage":      "FULL",
  "fromCache":     false
}
```

### AML routes (internal)

Pre-payment AML screening, behavioural profile management, and event history. These routes are internal to the DPX settlement rail and not accessible to external callers.

### `GET /.well-known/x402` — Payment discovery

Machine-readable payment requirements for agents.

### `GET /openapi.json` — OpenAPI spec

---

## VoP resolution tiers

Every check resolves automatically — no human queue.

| Result | Score | Settlement | Meaning |
|--------|-------|-----------|---------|
| `LEI_MATCH` | 100 | ✅ Proceeds | LEI matched exactly |
| `VERIFIED` | 90–100 | ✅ Proceeds | Strong identity match |
| `PROCEED_HIGH_CONFIDENCE` | 75–89 | ✅ Proceeds | Good match, minor discrepancy noted |
| `PROCEED_FLAGGED` | 55–74 | ✅ Proceeds | Moderate match, flagged in attestation |
| `PROCEED_UNVERIFIED` | 35–54 | ✅ Proceeds | Low match, marked unverified |
| `NOT_REGISTERED` | — | ✅ Proceeds | Wallet not in registry — no identity to check |
| `LEI_INACTIVE` | 100 | ✅ Proceeds | LEI matched but lapsed — warns counterparty |
| `BLOCKED` | <35 | ❌ Blocked | Identity mismatch — likely wrong payee |

---

## LEI verification

When a `submittedLei` is provided and matches the registered LEI, name matching is skipped entirely. An LEI exact match is the strongest possible verification signal — LEI status is verified against the global LEI registry on every check.

---

## AML risk tiers

| Risk Score | Tier | Action |
|-----------|------|--------|
| 0–24 | LOW | PROCEED |
| 25–49 | MEDIUM | PROCEED |
| 50–74 | HIGH | FLAG — AI reasoning layer evaluates and may escalate |
| 75–100 | CRITICAL | BLOCK (payment rejected immediately) |

Sanctions exposure always results in BLOCK, regardless of behavioural score.

---

## ESG fee surcharge tiers

| Score | Tier | Settlement surcharge |
|-------|------|---------------------|
| 85–100 | EXCELLENT | +0.00% |
| 70–84 | GOOD | +0.10% |
| 50–69 | AVERAGE | +0.25% |
| 30–49 | BELOW_AVERAGE | +0.40% |
| 0–29 | POOR | +0.50% |

Applied automatically on every DPX payment — institutions receive the surcharge breakdown in every settlement quote.

---

## Compliance coverage

| Regulation | Status |
|-----------|--------|
| FATF R16 (June 2025) | ✅ Satisfied when LEI match or score ≥ 75 |
| SEPA VoP (Oct 2025) | ✅ Name matching + LEI verification |
| EU MiCA Article 68 | ✅ Travel Rule identity verification |
| US GENIUS Act | ✅ Stablecoin transfer identity requirements |
| MiFID II | ✅ Counterparty identity audit trail |
| EU SFDR/CSRD | ✅ Transaction-level ESG documentation |
| Basel III | ✅ Counterparty risk classification |

---

## On-chain attestation

VoP checks produce verifiable compliance attestations anchored on Base mainnet. Compliance records are queryable on-chain — no access to the oracle required for verification.

---

## How it fits in the settlement flow

```
Payment initiator (agent / TMS / settlement system)
        │
        ▼
DPX Integration API
        │
        ├─ AML screen (pre-payment)
        │       │
        │   BLOCK → payment rejected immediately
        │   FLAG / PROCEED → continues
        │
        ├─ VoP verify  +  ESG score
        │       │
        │   VoPResponse { result, proceedSafe, score, attestation }
        │   ESGScore   { composite, feeTier, feeSurcharge }
        │
        ▼
Settlement executes on Base mainnet
```

---

## Links

- **Live API**: [compliance.untitledfinancial.com](https://compliance.untitledfinancial.com)
- **MCP server**: [mcp.untitledfinancial.com](https://mcp.untitledfinancial.com)
- **npm**: [@untitledfinancial/dpx-mcp](https://www.npmjs.com/package/@untitledfinancial/dpx-mcp)
- **Docs**: [docs.untitledfinancial.com](https://docs.untitledfinancial.com)

---

## License

BSD 3-Clause. Copyright (c) 2024-2026 Victoria Case / [Untitled_ LuxPerpetua Technologies, Inc.](https://untitledfinancial.com)
