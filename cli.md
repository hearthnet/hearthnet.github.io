---
title: Commands
---

{% include nav.html %}

# Commands

Every `hearth` command and flag. Run them with `npx @hearthnet/hearth`, or install once with `npm i -g @hearthnet/hearth` and type `hearth`.

`hearth <command> --help` prints a command's usage. A wrong flag stops the command before it writes anything.

| Command | What it does |
|---|---|
| [`sell`](#hearth-sell) | Hosts chains for pay. |
| [`status`](#hearth-status) | Prints your balances, offer and leases once. |
| [`stop`](#hearth-stop) | Closes your offer. |
| [`sweep`](#hearth-sweep) | Moves block rewards to your seller's key. |
| [`sell-coin`](#hearth-sell-coin) | Offers Hearth coin for sale. |
| [`burn`](#hearth-burn) | Burns coin from your seller's key. |
| [`earn`](#hearth-earn) | Earns Hearth coin by working for a sponsor. |
| [`unpin`](#hearth-unpin) | Takes a stored file down. |

## Flags most commands take

`unpin` takes only `--root` and `--sponsor-port`.

| Flag | Default | What it sets |
|---|---|---|
| `--market <path>` | `Nexus/hearth` | The market. |
| `--root <folder>` | a running node here or in `~/.lattice`, else Hearth's own | The node's folder. |
| `--node <url>` with `--token-file <file>` | none | A node elsewhere, and an operator token for it. |
| `--key <file>` | `<root>/hearth/seller.json` | The seller's key. |
| `--lattice <path>` | Hearth's own | The `lattice` command to use. |

## hearth sell

See [Sell hosting](sell.md).

**Your offer**

| Flag | Default | What it sets |
|---|---|---|
| `--price <coin>` | `1000` | Coin for one chain for one period. |
| `--period <time>` | `1d` | Market blocks, or hours, days or weeks: `12h`, `1d`, `2w`. |
| `--throughput <bytes>` | `200000` | The largest block rate you take, a second. |
| `--storage <bytes>` | `1000000` | The most new state you take, a block. |
| `--hashrate <n>` | 80% of what the miner measures | Hashes a second you promise each chain. |
| `--max-chains <n>` | no limit | Sell renewals only while this many are leased. |
| `--under <path>` | the market's parent | Another chain to sell under. Repeat it for more. |

**Being reached**

| Flag | Default | What it sets |
|---|---|---|
| `--public` | on with Hearth's own node | Open a Cloudflare tunnel to the node and its sponsor. |
| `--key-only` | off | No tunnel. |
| `--sponsor-url <url>` | none | Your own HTTPS address for the sponsor. |

**The sponsor**

| Flag | Default | What it sets |
|---|---|---|
| `--sponsor-port <port>` | `8650` | Where it listens. |
| `--sponsor-bin <path>` | Hearth's own | The program to run. |
| `--storage-rate <bytes>` | `10240` | Bytes it stores for one coin. |
| `--storage-budget <size>` | `256M` | The most it stores at once. `K`, `M`, `G` and `T` work. |

**Running**

| Flag | Default | What it sets |
|---|---|---|
| `--install` | off | Write services for the node and the seller, and print how to start them. |
| `--resume` | off | Stay closed if `hearth stop` closed the offer. The service uses it. |
| `--interval <seconds>` | `30` | How often it checks the market. |
| `--once` | off | Check once, then exit. |
| `--fee <coin>` | the node's lowest | The fee for each write. |
| `--burn <coin>` | none | Burn until this much has been burned for you, once. |
| `--burn-chain <path>` | the market | Where `--burn` burns. |

## hearth status

Prints once, without waiting for a sync. `--sponsor-port` says where your sponsor listens.

## hearth stop

```
hearth stop [--now] [--fee <coin>]
```

Closes your offer and waits, up to ten market blocks, until that is in a block. The seller goes on hosting what is paid, then exits.

`--now` stops hosting at once. Buyers lose the time they paid for, with no refund.

## hearth sweep

```
hearth sweep [--float 100] [--chain <path>] [--fee <coin>]
```

Moves block rewards from your sponsor's key to your seller's key, on one chain: the market, unless you name another you host. It leaves `--float` behind, and any fees the sponsor has promised.

It won't run while the seller or a sponsor does, since both would sign with the same key. It tells you how to pause the seller without closing your offer.

## hearth sell-coin

```
hearth sell-coin <coin> --price <nexus coin> [--float 100] [--again] [--fee <coin>]
```

Locks that much Hearth coin for sale, for one price for all of it. **It can't be cancelled.** Running it again with the same amount and price sends nothing, unless you add `--again`.

It won't run while the seller or a sponsor does.

## hearth burn

```
hearth burn <coin> --chain <path> [--fee <coin>]
```

Burns coin from your seller's key, on `Nexus` or `Nexus/hearth`. See [Burns](burns.md).

## hearth earn

```
hearth earn --sponsor <url> [--until <coin>] [--workers 1]
```

Works for a sponsor that pays out Hearth coin, until your key holds `--until`. By default that is enough for your offer's fees.

## hearth unpin

```
hearth unpin <cid> [--root <folder>] [--sponsor-port 8650]
```

Takes a file down from your sponsor and refuses it from then on. The seller must be running.
