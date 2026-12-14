# Live x402 v2 Smoke Test (`x402apis.dev` on Base Mainnet)

This walkthrough exercises `inflow`'s read-only 402 inspection and live x402 v2 payment commands against public Base Mainnet (`eip155:8453`, USDC) endpoints on `https://x402apis.dev` — no API key or account signup required.

## Endpoints Covered

| Endpoint | Method | Price (USDC, Base) | Output |
| --- | --- | --- | --- |
| `https://x402apis.dev/v1/domain-trust?domain=stripe.com` | `GET` | `$0.01` | Live DNS/MX/SPF/DMARC, RDAP age, HTTPS, 0–100 trust score |
| `https://x402apis.dev/v1/sec-snapshot?ticker=AAPL` | `GET` | `$0.02` | Live SEC EDGAR CIK, recent 10-K/10-Q/8-K filings, headline XBRL |
| `https://x402apis.dev/v1/company-dossier` | `POST` | `$0.025` | Unified domain trust + SEC + site signals JSON (`{"domain":"stripe.com"}`) |

Discovery manifests: `/.well-known/x402`, `/openapi.json`, `/.well-known/mcp.json`, `/.well-known/agent.json`, and Streamable HTTP MCP at `https://x402apis.dev/mcp` (for agents with an x402-capable client or wallet). All endpoints enforce fail-closed pre-settlement checks (no charge on upstream error) and emit deterministic SHA-256 receipts (`X-Delivery-Receipt-SHA256`).

## 1. Read-Only 402 Challenge Inspection (Free, No Settlement)

```bash
inflow x402 inspect "https://x402apis.dev/v1/domain-trust?domain=stripe.com" --format json
```

## 2. Live Base Mainnet Settlement (`$0.01` USDC)

```bash
inflow x402 pay "https://x402apis.dev/v1/domain-trust?domain=stripe.com" --format json
```
