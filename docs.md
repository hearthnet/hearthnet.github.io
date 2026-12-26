---
title: Hearth docs
---

{% include nav.html %}

![Hearth](assets/lockup-horizontal-color.svg){: width="320"}

Hearth is a hosting market for app chains. Hosts sell hosting by the day from their own machines. App developers pay them up front. Anyone can compare the hash rate a host promised with what its chains got.

There is no Hearth server. The market is itself a chain, `Nexus/hearth`, on [Lattice](https://lattice.build/docs/) mainnet. The web app reads it from any node that hosts it.

**The market opened on 24 December 2026.** Expect few hosts and few apps at first.

## Host apps

- [Sell hosting](sell.md): one command, what it runs, what you earn, how to stop.
- [Blocks and mining](mining.md): what your processor does, and where rewards go.
- [Burns](burns.md): show buyers you have something at stake.
- [Commands](cli.md): every command and flag.

## Build an app

- [Launch an app](launch.md): describe it, pay hosts, use it, renew.
- [How it works](how-it-works.md): the market's records, buying coin, and what you do and don't have to trust.
- [FAQ](faq.md): limits, privacy, refunds.
- [Comments](comments.md): ask a question, with no account and no coins.

## Source

The code is at [github.com/hearthnet/hearth](https://github.com/hearthnet/hearth). The package is `@hearthnet/hearth`. It needs Node.js 22 or later.
