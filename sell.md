---
title: Sell hosting
---

{% include nav.html %}

# Sell hosting

Host other people's app chains on a machine you own, and get paid up front in Hearth coin.

```
npx @hearthnet/hearth sell
```

You need Node.js 22 or later, on macOS (Apple silicon) or Linux (x86-64), and a machine that stays online.

## Before you start

- **It keeps one processor core busy, all the time.** Hosting means mining every chain you host. The node itself needs some processor time, memory and disk too.
- **Chains you host are served from your machine.** Their data is public, and buyers choose what goes in it. See [What you serve](#what-you-serve).
- **You earn Hearth coin, not money.** The market and its coin opened in December 2026. You can offer the coin for sale, but nobody is obliged to buy it.

## What the command does

1. **Runs a node.** The first time, it downloads a node and a sponsor into `~/.hearth/bin`, checks each against a SHA-256 written into Hearth, and makes the node in `~/.hearth/node`. The node's log is `~/.hearth/node/node.log`.
2. **Makes your key** at `~/.hearth/node/hearth/seller.json`. It prints the address, never the key. **Back this file up:** it holds what buyers pay you.
3. **Syncs the market.** This takes a few minutes the first time. It prints `syncing market: h / H` and writes nothing until it is done.
4. **Measures your miner** for a minute, so it knows what hash rate to promise.
5. **Writes your offer**, once your key holds the coin for its fees. That coin comes from the first blocks it mines, so you don't have to send any.
6. **Hosts each chain you are paid for**, until its paid time ends.

It then checks the market every 30 seconds. Stop the command and the node, miner and sponsor stop with it. To keep it running, see [Run it as a service](#run-it-as-a-service).

## Your offer

| Flag | Default | What it sets |
|---|---|---|
| `--price` | `1000` | Hearth coin for one chain for one period. |
| `--period` | `1d` | The period: market blocks, or `12h`, `1d`, `2w`. |
| `--throughput` | `200000` | The largest block rate you take, in bytes a second. |
| `--storage` | `1000000` | The most new state a block you take, in bytes. |
| `--hashrate` | 80% of what your miner measures | The hash rate you promise each chain. |
| `--max-chains` | no limit | Once this many chains are leased, sell renewals only. |
| `--under` | the market's parent | Another chain to sell under. Repeat it for more. |

Run it again with other flags to change the offer. Leases already paid keep their terms.

**Why 80%?** Blocks come at random, so a day's work falls short of your full rate about half the time.

## What you earn

- **Leases.** Each buyer pays your price for every period up front, straight to your seller's key.
- **Block rewards.** Each block you make on the market pays 1,000 coin. The market aims for one block a minute, shared among all its hosts by hash rate. These go to your sponsor's key.

**Move block rewards to your seller's key** with `hearth sweep`, while the seller is paused.

**Spend it** on hosting from anyone, or **offer it for sale**:

```
npx @hearthnet/hearth sell-coin 300000 --price 3000
```

This locks 300,000 Hearth coin until someone pays 3,000 Nexus coin for all of it. **There is no cancel.** The payment goes straight to your address on Nexus, with nothing to claim.

## Your record

Buyers see the hash rate you promised each chain and what it got over the last day, whoever mined it. Nothing takes coin back if you fall short, but buyers can see it and need not renew.

Your record is the chains you host now. A new host has none, so you may want to [burn some coin](burns.md) to show you have something at stake.

## Check on it

```
npx @hearthnet/hearth status
```

It prints your balances, your offer, the chains you are paid to host and until when, what each got against its promise, and the cheapest Hearth coin on sale.

## Run it as a service

```
npx @hearthnet/hearth sell --install
```

This writes services for the node and the seller (systemd on Linux, launchd on macOS) and prints the commands that start them. It starts nothing itself.

## Being reachable

`hearth sell` opens a free Cloudflare tunnel to your node, so web pages can read and write the chains you host without you opening a port. Its address changes each time it starts. Use `--key-only` for no tunnel, or `--sponsor-url` with an HTTPS address of your own.

## The sponsor

Beside the node runs a sponsor. It pays write fees for visitors, who pay with a few seconds of their device's work, and stores files for people who pay the same way. It uses the block rewards.

- `--storage-budget` is the most it stores at once: `256M` by default.
- `--storage-rate` is how many bytes one coin buys: `10240` by default.

## What you serve

**Everything you host comes from your internet connection**: the chains, whose rules let their users write what they like, and files stored through your sponsor. Some of it may be unlawful where you live, or against your provider's terms.

Take a stored file down with:

```
npx @hearthnet/hearth unpin <cid>
```

It is removed and refused from then on. Whoever paid for it gets no refund. To stop hosting a chain at once, see below.

## Stop

```
npx @hearthnet/hearth stop
```

This closes your offer. The seller keeps hosting the chains already paid for, then exits when the last one ends.

`hearth stop --now` stops hosting at once. Your buyers lose the time they paid for, with no refund.

## Use a node you already run

Give `--root <its folder>`, or `--node <url> --token-file <file>` for one elsewhere. It must be version 5.1.0 or newer. Run one seller per node.

## Coming from an older Hearth

This version can't read chains kept by Hearth 3.2.0 or older. If buyers still have paid time with you, finish it with the version you have. Then move `~/.hearth/node/chains` away and start again. Hearth never deletes it for you.
