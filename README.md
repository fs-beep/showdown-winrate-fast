# Showdown Winrate Checker — Serverless Proxy (Next.js + Tailwind)

Calls the MegaETH RPC **server-side** via `/api/eth` to avoid browser CORS/mixed-content.

- RPC: `https://carrot.megaeth.com/mafia/rpc/203gha2ymvvv8531d14umthkq9ug0ct7z3b8am7b` (hardcoded on server)
- Contract: `0xae2afe4d192127e6617cfa638a94384b53facec1` (hardcoded on server)
- Date pickers with min date **2025-07-25**, presets, player filter
- Dominant class + per‑class winrate
- Fast path: single `eth_getLogs`; fallback: 100k chunk batches (no artificial delays)
- Node `20.x`

## Dev
```bash
npm i
npm run dev
# http://localhost:3000
```

## Deploy (Vercel)
Push to GitHub → import. You can override with env vars `RPC_URL` and `CONTRACT_ADDRESS` if desired.
