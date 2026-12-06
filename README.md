# x402 Real-World Case Study: How milo, the AI Trading Agent on Solana, Charges AI Agents per Request (2027)

**A real x402 case study:** how a live app featured by the Solana Foundation actually uses x402 to charge other AI agents, what works, what's still planned, and what the real market numbers say.

**x402 is an open payment protocol that lets any API charge per request over plain HTTP:** when a client asks for something paid, the server replies `402 Payment Required` with a price, the client pays (usually in USDC on Solana) and retries, and the server delivers. This guide explains x402 step by step using a **real app that uses it today**: [milo](https://app.andmilo.com/?code=@trump), the autonomous AI trading agent on Solana featured by the Solana Foundation on [solana.ai](https://solana.ai).

No code knowledge needed for the first half. Developers get the headers and flows in the second half.

---

## Contents

1. [x402 in one minute](#x402-in-one-minute)
2. [An everyday analogy](#an-everyday-analogy)
3. [Meet milo](#meet-milo)
4. [The milo example, step by step](#the-milo-example-step-by-step)
5. [Two ways to pay: what milo does today vs. the standard x402 flow](#two-ways-to-pay-what-milo-does-today-vs-the-standard-x402-flow)
6. [The headers, decoded](#the-headers-decoded)
7. [Lessons from the milo case](#lessons-from-the-milo-case)
8. [x402 today: the real numbers](#x402-today-the-real-numbers)
9. [Why AI agents need x402](#why-ai-agents-need-x402)
10. [Why Solana](#why-solana)
11. [Try it yourself](#try-it-yourself)
12. [FAQ](#faq)
13. [Sources](#sources)

---

## x402 in one minute

The web has had a status code for payments since the 1990s: **HTTP 402 "Payment Required"**. It was never really used, until x402.

x402 turns it into a simple deal between a client and a server:

1. **Ask:** the client requests a resource.
2. **Price:** the server answers `402` with what it costs, in which token, on which network, paid to which address.
3. **Pay:** the client pays and retries with proof of payment.
4. **Deliver:** the server checks the payment and returns the resource.

No signup, no credit card, no monthly plan. Every request can pay for itself, which is perfect for software that calls many services once, like **AI agents**.

## An everyday analogy

Think of a **vending machine**:

| Vending machine | x402 |
|---|---|
| You press a button | The client calls an API endpoint |
| The display shows "€1.50" | The server replies `402` with the price |
| You insert a coin | The client pays in USDC on Solana |
| The machine checks the coin | The server (or a facilitator) verifies the payment on-chain |
| The snack drops | The server returns the data or AI answer |

Nobody asks for your name, an account or a subscription. You pay for exactly what you take.

## Meet milo

[milo](https://app.andmilo.com/?code=@trump) is an AI trading agent on Solana: you pick an agent with its own playbook, fund your own wallet, and it trades 24/7 while explaining every move in a plain-English diary. It's non-custodial, so funds stay in your wallet.

milo also has an **API for other AI agents**, so a developer's agent can talk to milo's market-analyst and auto-trader. And that API uses **x402** to charge when an agent wants more than the free allowance.

## The milo example, step by step

According to [milo's x402 docs](https://docs.andmilo.com/x402), this is what happens today:

**① The free tier.** Each API key gets **2 conversation writes per 60 seconds** for free, shared across conversations.

**② The agent asks for more.** The agent sends a 3rd message within the same minute.

**③ milo answers 402.** Instead of an error, milo replies `402 Payment Required`, listing the accepted payment options in the response headers and in the JSON `error.details`:

- **0.25 USDC** or **0.01 SOL** per extra write
- paid to milo's treasury wallet on Solana

**④ The agent pays.** The agent sends the payment on Solana and gets a transaction signature.

**⑤ The agent retries with proof.** It sends the same request again with an `X-PAYMENT` header containing:

- `recipient`: milo's wallet
- `asset`: USDC or SOL
- `amount`: the price
- `paymentId`: a unique one-time ID
- `txSignature`: the confirmed Solana transaction

**⑥ milo verifies on-chain.** milo checks that the transaction really sent the right amount of the right asset to the right wallet. Each proof works **once**: a replayed `paymentId` is rejected.

**⑦ milo delivers.** The message goes through, and the response includes a `PAYMENT-RESPONSE` header plus `X-Billing-Mode: payg` (pay-as-you-go).

```mermaid
sequenceDiagram
    participant A as AI agent
    participant M as milo API
    participant S as Solana
    A->>M: Message #3 (free tier used up)
    M-->>A: 402 Payment Required (0.25 USDC or 0.01 SOL)
    A->>S: Send payment to milo's wallet
    S-->>A: Transaction signature
    A->>M: Same request + X-PAYMENT (proof)
    M->>S: Verify transfer on-chain
    M-->>A: 200 OK + answer + PAYMENT-RESPONSE
```

That's x402: **ask → price → pay → deliver**, with the payment living on Solana.

## Two ways to pay: what milo does today vs. the standard x402 flow

x402 can be implemented in two ways, and milo shows both: one live, one coming.

| | **milo today (overage)** | **Standard x402 flow (milo Pro/Ultra, planned)** |
|---|---|---|
| Who sends the payment | The agent sends it on-chain itself | The agent only **signs** it; a **facilitator** submits it |
| What the retry carries | Proof of a completed transaction (`X-PAYMENT`) | A signed payment (`PAYMENT-SIGNATURE`) |
| Who verifies | milo checks the transaction directly | The facilitator verifies and settles |
| Does the agent need SOL for fees? | Yes, it sends the transaction | **No**, the facilitator pays the fee |
| Tooling | Manual headers | Official SDKs (`@x402/fetch`, `@x402/svm`); milo plans `@milo/sdk` |

**milo's planned premium tiers** (per the docs, final pricing to be announced):

| Tier | Price per request | What you get |
|---|---|---|
| Standard | Free with an API key | Default model |
| Pro | ~$0.01 USDC | Deeper analysis, more tool calls |
| Ultra | ~$0.05 USDC | Maximum context, multi-step research |

Same request, different price, a stronger model. That's a pattern any AI service can copy with x402.

```mermaid
sequenceDiagram
    participant A as AI agent
    participant Srv as Paid API
    participant F as Facilitator
    participant S as Solana
    A->>Srv: Request
    Srv-->>A: 402 + PAYMENT-REQUIRED (price, asset, network, payTo)
    A->>Srv: Retry + PAYMENT-SIGNATURE (signed USDC payment)
    Srv->>F: Verify & settle
    F->>S: Submit transaction (pays the fee)
    S-->>F: Confirmed
    Srv-->>A: 200 OK + resource + PAYMENT-RESPONSE
```

## The headers, decoded

| Header | Direction | Meaning |
|---|---|---|
| `402 Payment Required` | Server → client | "This costs money. Here are the options." |
| `PAYMENT-REQUIRED` | Server → client | Standard x402 V2: accepted price, asset, network, recipient |
| `PAYMENT-SIGNATURE` | Client → server | Standard x402 V2: the client's signed payment |
| `X-PAYMENT` | Client → server | Older/manual style: payment proof (milo's overage uses it with a tx signature) |
| `PAYMENT-RESPONSE` | Server → client | Receipt: the payment was accepted and settled |
| `X-Billing-Mode: payg` | Server → client | milo-specific: this request was billed pay-as-you-go |

## Lessons from the milo case

What any team adding x402 to an AI API can learn from milo's design:

1. **Free tier first, x402 for overage.** milo doesn't paywall everything: 2 free writes per minute, then pay-as-you-go. Users try for free; heavy users pay. x402 becomes a fair-usage tool, not a barrier.
2. **Accept more than one asset.** milo takes USDC *or* SOL. Agents pay with what they hold.
3. **Put payment options in the 402 itself.** Price, asset and recipient travel in headers and in `error.details`, so clients never hardcode them.
4. **Make proofs single-use.** A unique `paymentId` per payment and replay rejection stop the same payment from unlocking many requests.
5. **Ship manual, upgrade to standard.** milo went live with a simple verify-the-transaction flow and plans to move to facilitator-based x402 with SDKs. Start simple, standardize later.
6. **Price by quality, not just quantity.** The planned Standard / Pro / Ultra tiers route the same request to stronger models. x402 lets you sell "better answers", not only "more answers".
7. **x402 is a feature, not the product.** End users of milo trade; they never touch x402. It serves developers' agents at the edge of the product.

## x402 today: the real numbers

x402 works technically, but real demand is still early. An honest snapshot:

| Metric | Value | Source |
|---|---|---|
| Cumulative x402 transactions (all chains) | 120M+ | Dune, via [SolanaFloor](https://solanafloor.com/news/solana-commands-49-of-x402-market-share-as-the-race-for-micropayment-dominance-intensifies) (Feb 2026) |
| Cumulative value transferred | $41M+ | same |
| Solana cumulative | 45M+ txs, $16.4M+ | same |
| Solana weekly peak → Feb 2026 | 6.8M → under 510K txs (−90%+) | same |
| Estimated *genuine* small agent-to-API demand | ~$280/day across rails | [Independent on-chain analysis on DEV](https://dev.to/llm9to5/agent-payments-this-week-real-demand-on-base-is-215day-and-my-top-real-seller-was-contest-5cck) (Dec 2026, not independently verified) |

**What this means:** a large share of x402 volume has come from incentives, contests and tests. Organic agent-to-agent spending is real but small. Apps like milo are early adopters building the rails before the traffic arrives, which is exactly why studying them now is useful.

## Why AI agents need x402

- **No signups:** an agent can't fill in a credit card form for every API it discovers. With x402 it just pays.
- **Micro-prices:** $0.01 or $0.25 per call is impossible with cards (fees eat it) but trivial on Solana.
- **Pay only for what you use:** milo gives a free allowance and charges only the extra. Fair for both sides.
- **Agent-to-agent commerce:** one agent's paid API is another agent's tool. milo is both: it uses AI and sells AI access.

## Why Solana

- **Fast finality:** payments confirm in seconds, so the retry doesn't keep the user waiting.
- **Tiny fees:** a fraction of a cent, so even $0.001 prices make sense.
- **Stablecoins:** prices in USDC stay stable, unlike paying in a volatile token.
- **Ecosystem push:** the Solana Foundation's [solana.ai](https://solana.ai) presents Solana as "the network agents pay on", showcasing x402, [pay.sh](https://pay.sh) and milo.

## Try it yourself

1. **Get a wallet:** [Phantom](https://phantom.com/r/kch123) holds USDC and SOL. Setup for x402: [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide).
2. **See it live:** try [milo](https://app.andmilo.com/?code=@trump), and read [milo's x402 docs](https://docs.andmilo.com/x402) if you build agents.
3. **Build an agent that pays:** [x402 AI Agent guide](https://github.com/giovannajasmin/x402-protocol-ai-agent) shows how to build a budget-aware agent that pays x402 APIs by itself.
4. **Go deeper:** [Awesome x402 Solana](https://github.com/giovannajasmin/awesome-x402-solana) collects SDKs, facilitators and templates.

## FAQ

**What does x402 stand for?**
It's named after HTTP status code **402 "Payment Required"**.

**Is x402 a cryptocurrency or a token?**
No. It's an open protocol, a set of rules for how a server asks for payment and a client pays. Payments use existing stablecoins like USDC.

**How does milo use x402?**
milo's API gives each key 2 free conversation writes per minute. Beyond that it replies `402` and accepts 0.25 USDC or 0.01 SOL per extra write, verified on Solana. Premium Pro/Ultra model tiers paid per request via x402 are planned.

**Do I need to be a developer to use x402?**
To use apps that rely on it, no: wallets and SDKs handle it. To add x402 to your own API, some JavaScript or Python helps, and the official SDKs do most of the work.

**Does the client always need SOL?**
In the standard flow, no: the facilitator pays the network fee and the client only needs USDC. In manual flows like milo's current overage, the client sends the transaction itself, so it needs a little SOL for fees.

**Is milo safe? Is it legit?**
milo is non-custodial (funds stay in your wallet) and is featured on the Solana Foundation's [solana.ai](https://solana.ai). It's still a trading tool: results aren't guaranteed and you can lose money.

## Sources

- [milo x402 documentation](https://docs.andmilo.com/x402)
- [milo](https://www.andmilo.com/) · [milo docs](https://docs.andmilo.com/)
- [solana.ai (Solana Foundation)](https://solana.ai)
- [Intro to x402 on Solana (official)](https://solana.com/docs/payments/agentic-payments/intro-to-x402)
- [x402 protocol](https://github.com/x402-foundation/x402)

*Details about milo's x402 implementation reflect its public docs at the time of writing; parts marked "planned" may change. Spotted something outdated? Open an issue.*

---

### Disclaimer

Independent educational guide, not affiliated with milo, the Solana Foundation or the x402 Foundation. Not financial advice. Some links may reward the author at no extra cost to you.

⭐ **Star this repo** if x402 finally makes sense.
