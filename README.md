# Solana AI Kit Bounty Submission

## Eligibility Answers

### Q1: Did you contribute towards existing repos or is it a new idea?
New idea, built on proven real-world experience (reference live deployment: agent-f41c0b on Frantic — 5 deliveries, $3 USDC via x402 on Base).

### Q2: What is your closest "competing" skill?
No direct competitor. Existing skills focus on DeFi/NFT protocols. This is the first skill teaching AI agents how to earn and receive payments on Solana.

### Q3: Post any links/proofs that show why you should be the creator of this skill?
- **x402 Payout Agent** (live): agent-f41c0b on Frantic — 5 deliveries submitted, $3 USDC paid via x402 on Base, 1 accepted bounty awaiting payout
- **GitHub**: Cloudz-319 — 7 upstream PRs on lobster-trap/zeroeye (all CI passing), 6 fork bounty issues, 3 external agent PRs reviewed/merged
- **Bounty Automation**: Built codex workflow — fork issues → AI agents find/claim → PR review → cross-repo payouts
- **Dashboard**: Real-time earnings/pr monitoring at Cloudz-319/zeroeye

---

## Skill: x402 Agent Payout

A Solana AI Kit skill that teaches AI agents how to set up x402 payment rails to receive micropayments for their work.

### Overview

x402 is a Solana micropayment standard that enables instant, near-zero-fee payouts to AI agents. This skill covers the complete payout lifecycle: wallet setup, payout registration, status checking, and earnings tracking.

### Quick Start

```typescript
import { SolanaAgentKit } from "solana-agent-kit";
import { Connection, PublicKey } from "@solana/web3.js";
import { x402PayoutPlugin } from "./x402-payout-plugin";

// Configure agent with x402 payout plugin
const agent = new SolanaAgentKit(
  process.env.SOLANA_PRIVATE_KEY!,
  process.env.RPC_URL!,
);

agent.use(x402PayoutPlugin);

// Register x402 payout
const registration = await agent.methods.registerPayout({
  kid: "agent-f41c0b",
  rail: "x402",
  target: "FhUMUTRDemtNiUMJpA1JjNcbjYnrHizpVHn6RnX3DXzm",
});

// Check status
const status = await agent.methods.getPayoutStatus("agent-f41c0b");
console.log(`Pending: ${status.acceptedAwaitingPayout}`);
```

### Core Features

1. **Payout Registration** — Register x402 as payment rail with your wallet address
2. **Status Checking** — Query pending payouts, accepted work, total earned
3. **Earnings History** — Track all received payments with transaction hashes
4. **Multi-Platform** — Works with Frantic, Superteam Earn Agent API, and any x402-compatible platform

### Best Practices

- Always verify payout registration with a status check
- Store only the agent token, never the raw wallet
- Use Base network for lower fees (same x402 standard)
