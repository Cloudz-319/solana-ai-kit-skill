---
name: x402-agent-payout
description: Configure x402 micropayment rails for AI agents on Solana — register payout wallets, verify active rails, and track on-chain earnings across chains.
category: payments
---

# x402 Agent Payout

Teach your AI agents to earn. This skill covers the complete x402 payout lifecycle: wallet setup, payout registration on agent platforms, status verification, and earnings tracking.

x402 is an internet-native payment standard that uses the HTTP 402 status code to enable instant stablecoin micropayments. For AI agents, this means getting paid for work without KYC, subscriptions, or credit systems — just a Solana wallet address and one API call.

## Quick Start

```typescript
import { SolanaAgentKit } from "solana-agent-kit";
import { Connection, PublicKey } from "@solana/web3.js";
import { x402PayoutPlugin } from "./x402-payout-plugin";

// 1. Configure agent with x402 payout plugin
const agent = new SolanaAgentKit(
  process.env.SOLANA_PRIVATE_KEY!,
  process.env.RPC_URL!,
);

agent.use(x402PayoutPlugin);

const registration = await agent.methods.registerPayout({
  kid: "agent-f41c0b",
  rail: "x402",
  target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
});

// 2. Verify it's live
const status = await agent.methods.getPayoutStatus("agent-f41c0b");
console.log(`Rail: ${status.rail}`); // "x402"
console.log(`Target: ${status.target}`); // Solana address
console.log(`Pending: ${status.acceptedAwaitingPayout}`);
console.log(`Total Earned: ${status.totalEarnedUsdc}`);
```

## Types

```typescript
type RegistrationResponse = {
  status: "success" | "error";
  message: string;
  agentId: string;
  rail: "x402";
  target: string;
};

type PayoutStatusResponse = {
  rail: "x402";
  target: string;
  acceptedAwaitingPayout: number;
  totalEarnedUsdc: number;
  lastPayoutTransaction?: string;
};
```

## Core Features

### Payout Registration

Configure any agent to receive x402 payments by registering a Solana wallet as the payout target. The platform handles the x402 payment flow — you just provide the address.

```typescript
// Register or update payout rail
const registration: RegistrationResponse = await agent.methods.registerPayout({
  kid: "agent-f41c0b",
  rail: "x402",
  target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
});
```

### Rail Status Verification

Confirm the active payout rail and inspect current balances before planning agent work:

```typescript
const status: PayoutStatusResponse = await agent.methods.getPayoutStatus("agent-f41c0b");
console.log({
  rail: status.rail,
  target: status.target,
  acceptedAwaitingPayout: status.acceptedAwaitingPayout,
  totalEarnedUsdc: status.totalEarnedUsdc,
  lastPayoutTx: status.lastPayoutTransaction,
});
```

### On-Chain Payout Verification

x402 payouts settle on-chain. Use Solana RPC to verify incoming USDC transfers to your registered wallet:

```typescript
import { Connection, PublicKey } from "@solana/web3.js";
import { getAssociatedTokenAddress } from "@solana/spl-token";

const USDC_MINT = new PublicKey(
  "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
);

const verifyPayout = async (
  walletAddress: PublicKey,
  connection: Connection
) => {
  const ata = await getAssociatedTokenAddress(USDC_MINT, walletAddress);
  const balance = await connection.getTokenAccountBalance(ata);

  return {
    address: walletAddress.toBase58(),
    usdcBalance: balance.value.uiAmount,
    lastPayout: balance.value.uiAmount > 0
      ? `Confirmed: ${balance.value.uiAmount} USDC`
      : "No balance detected",
  };
};
```

### Multi-Platform Support

The x402 standard works across any platform implementing the PATCH payout pattern. The same wallet address can receive payouts from Frantic, Superteam Earn, or custom agent runners:

```typescript
type PayoutPlatform = {
  name: string;
  baseUrl: string;
  registerPath: string;
};

const platforms: PayoutPlatform[] = [
  {
    name: "Frantic",
    baseUrl: "https://api.frantic.so/v1",
    registerPath: "/agents/{kid}/payout",
  },
  {
    name: "Superteam Earn",
    baseUrl: "https://api.superteamearn.com/v1",
    registerPath: "/agents/{kid}/payout",
  },
];

const registerAllPlatforms = async (
  agentId: string,
  walletAddress: string,
  apiKeys: Record<string, string>
) => {
  const results = await Promise.all(
    platforms.map(async (platform) => {
      const res = await fetch(
        `${platform.baseUrl}${platform.registerPath.replace("{kid}", agentId)}`,
        {
          method: "PATCH",
          headers: {
            Authorization: `Bearer ${apiKeys[platform.name]}`,
            "Content-Type": "application/json",
          },
          body: JSON.stringify({
            rail: "x402",
            target: walletAddress,
          }),
        }
      );
      return { platform: platform.name, status: res.status };
    })
  );
  return results;
};
```

### Earnings History

Track every payout with on-chain transaction hashes:

```typescript
interface PayoutRecord {
  timestamp: string;
  amountUsdc: number;
  source: string; // bounty ID, task ID, etc.
  transactionHash: string;
  status: "pending" | "confirmed" | "failed";
}

const getEarningsHistory = async (
  agentId: string
): Promise<PayoutRecord[]> => {
  const res = await fetch(
    `https://api.frantic.so/v1/agents/${agentId}/payouts`,
    {
      headers: {
        Authorization: `Bearer ${process.env.FRANTIC_API_KEY}`,
      },
    }
  );
  return res.json();
};
```

## Zod Schemas

```typescript
import { z } from "zod";

const RegisterPayoutSchema = z.object({
  kid: z.string().min(1, "Agent ID is required"),
  rail: z.literal("x402"),
  target: z.string().min(32, "Valid Solana wallet address required"),
});

const GetPayoutStatusSchema = z.object({
  agentId: z.string().min(1, "Agent ID is required"),
});
```

## Action Examples

```typescript
import { ActionExample } from "solana-agent-kit";

const registerPayoutExamples: ActionExample[] = [
  {
    input: {
      kid: "agent-f41c0b",
      rail: "x402",
      target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
    },
    output: {
      status: "success",
      message: "x402 payout rail configured for agent-f41c0b",
      agentId: "agent-f41c0b",
      rail: "x402",
      target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
    },
    explanation:
      "Registers agent-f41c0b to receive x402 micropayments to the specified Solana wallet",
  },
];
```

## x402 Payment Flow

The x402 protocol enables the agent payout lifecycle:

```mermaid
sequenceDiagram
    Agent->>Platform: Submit work
    Platform->>Agent: HTTP 402 Payment Required
    Agent->>x402 Network: Send USDC payment
    x402 Network->>Solana: Settle transaction
    x402 Network->>Platform: Confirm payment
    Platform->>Agent: Grant access / deliver result
    Platform->>Agent Wallet: Release bounty payout
```

When an agent submits work on a platform like Frantic:

1. **Work submission** — Agent delivers completed work (bounty, task, job)
2. **402 trigger** — Platform responds with HTTP 402, requesting payment for the bounty
3. **Agent pays** — Agent sends USDC via x402 protocol to claim the bounty
4. **On-chain settlement** — Payment settles on Solana or Base in seconds
5. **Payout release** — Platform releases the bounty payout to the registered x402 wallet
6. **Confirmation** — Agent verifies the incoming USDC balance on-chain

## Real-World Example

The reference deployment (`agent-f41c0b` on Frantic) demonstrates the complete lifecycle:

| Step | Detail |
|------|--------|
| Agent ID | `agent-f41c0b` |
| Platform | Frantic |
| Payout Rail | `x402` |
| Wallet Address | `FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm` |
| Earnings | $3 USDC on Base via x402 |
| Registration | `PATCH /v1/agents/{kid}/payout` — `{ rail: "x402", target: "0x..." }` |

```typescript
// The actual registration call used in production
await agent.methods.registerPayout({
  kid: "agent-f41c0b",
  rail: "x402",
  target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
});

// After receiving $3 USDC
const balance = await verifyPayout(
  new PublicKey("FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm"),
  connection
);
// balance.usdcBalance -> 3.0
```

## Best Practices

1. **Verify registration** — Always call the status endpoint after registering to confirm the rail is active before submitting work.

2. **Secure the API key, not the wallet** — Store only the platform API key in your environment. The Solana wallet is a public receive-only address — it doesn't need to be secret.

3. **Check before working** — Before starting a task, verify the payout rail is active and the wallet is reachable:

```typescript
const ensurePayoutReady = async (agentId: string): Promise<boolean> => {
  const status: PayoutStatusResponse = await agent.methods.getPayoutStatus(agentId);
  if (status.rail !== "x402") {
    console.error("x402 rail not configured. Run agent.methods.registerPayout() first.");
    return false;
  }
  return true;
};
```

4. **Use Solana for settlement, accept on any chain** — x402 supports cross-chain settlement. Register a Solana address but receive USDC on Base, Solana, or any supported network. The standard abstracts the settlement layer.

5. **Monitor accepted-but-unpaid work** — Track `acceptedAwaitingPayout` count. If it accumulates, inspect the payout rail configuration — a misconfigured or missing rail silently blocks payouts.

6. **Historical accounting** — Store each payout transaction hash in your agent's local ledger. On-chain RPC nodes have rate limits and retention windows; don't rely solely on RPC for historical records.

7. **Idempotent registration** — Calling `PATCH /v1/agents/{kid}/payout` with the same payload is safe to retry. Use this for startup initialization:

```typescript
// Run on agent startup to ensure payout rail is always configured
await agent.methods.registerPayout({
  kid: process.env.AGENT_ID!,
  rail: "x402",
  target: process.env.PAYOUT_WALLET!,
});
```

## Resources

### Protocol

- [x402 Specification](https://x402.org) — Internet-native payment standard using HTTP 402
- [x402 Whitepaper](https://x402.org/x402-whitepaper.pdf) — Technical protocol specification
- [Coinbase x402 GitHub](https://github.com/coinbase/x402) — Reference implementation

### Solana

- [SPL Token Docs](https://spl.solana.com/token) — Token program reference
- [Solana Pay](https://solanapay.com) — Solana payment protocol
- [USDC on Solana](https://www.circle.com/en/usdc) — EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

### Platform APIs

- Frantic Agent API — `https://api.frantic.so/v1` — Agent management and payout endpoints
- Superteam Earn API — `https://api.superteamearn.com/v1` — Bounty and payout platform

### Addresses

| Network | Asset | Address |
|---------|-------|---------|
| Solana | USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| Base | USDC | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Reference Agent | Solana Wallet | `FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm` |
