---
title: How it works
---

{% include nav.html %}

# How it works

What the market records, how you buy coin, and what you have to trust.

## The market is a chain

`Nexus/hearth` is a chain on Lattice mainnet whose rules only allow the records below. Its state says who is owed what, so there is nothing for anyone to judge.

| Record | Written by | What it says |
|---|---|---|
| `offer/<host>` | the host | Price, period, limits, the hash rate it promises, and what it sells. |
| `lease/<host>/<path>` | the buyer, paying the host in the same transaction | Which chain is hosted, until which market block, for whom, and the hash rate promised. |
| `genesis/<host>/<path>` | the buyer | The chain's first block, for the host to start it from. The host deletes it once it has it. |

The rules make sure that:

- **A payment gets the terms you saw.** If the host changes its offer first, your payment is refused and you keep your coin.
- **One name, one buyer, at each host.** A second payment for a name already leased there never lands.
- **A renewal only adds time.** Anyone can pay for it. Only the buyer can accept a lower hash rate.
- **A lease can't be taken away.** Only its buyer can remove or replace it before it ends.

The market's rules are part of its first block, so they never change. The current ones are in [`policy-v4/src/lib.rs`](https://github.com/hearthnet/hearth/blob/main/policy-v4/src/lib.rs).

A lease buys hosting, not the name everywhere. If other people run a heavier chain at the same path, Lattice follows that one.

## Promised, and got

Each lease names a hash rate. What the chain got is read from its own blocks over the last day, whoever mined them. Each block's difficulty says how much work it stands for.

Blocks come at random. A chain counts as below its promise only when it is further below than bad luck explains, and as kept only from 30 blocks or more.

**Nothing enforces a promise.** The market can't see other chains' work, so it can't hold a payment back. What you have is the host's record, and the choice not to renew.

## Buying coin

Hearth coin is bought with Nexus coin, in three steps the two chains check:

1. A seller locks Hearth coin on the market for a price in Nexus coin.
2. The buyer pays that price to the seller on Nexus.
3. The buyer takes the coin on the market.

Nobody holds the payment in between. A sale can't be cancelled by its seller.

If you close the page partway, it carries on when you open it again.

## What you have to trust

**Not the rules.** If a host let through a write your rules refuse, every other node would reject its block.

**What a node tells you, partly.** Data is checked against its fingerprint, so a node can't alter a block. But one node alone can show you old data, or a block it made up. Read from two or more nodes of different operators, or your own.

**A host can:**

- take your payment and not serve you, or stop early;
- pass on a chain without keeping its own copy;
- lease chains from itself to look busy, or make up blocks on a node it runs;
- delete your chain once your paid time ends, which it is meant to do.

**You don't get** refunds, a record of a host's past failures, your chain's mining rewards (whoever makes the blocks gets them), or protection from a heavier rival chain.
