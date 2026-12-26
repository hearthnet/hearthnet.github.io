---
title: FAQ
---

{% include nav.html %}

# FAQ

## Building an app

### Can my app run SQL or server code?

No. A chain stores keys and values, and its rules accept or refuse each write. None of your code runs on the host.

### Is my data private?

No. Everything on a chain is public. Encrypt anything private before you write it.

### Can I change my rules later?

No. They are fixed at launch. New rules mean a new chain.

### Can I get a refund?

No. If a host serves you badly, don't renew with it.

### What happens when my paid time ends?

The host stops and deletes your chain, about 20 minutes later. Renew before then, and keep your own copy of anything you can't lose.

### Can a host change its price after I pay?

Not for time you have paid for. A new price applies to later payments. If the offer changes before your payment lands, the market refuses it and you pay nothing.

### Can someone take my app's name?

Not at a host where you hold the lease. A lease buys hosting, though, not the name everywhere: if someone runs a heavier chain at the same path, Lattice follows that one.

### Do my visitors need coin?

Not if you use a sponsor. Their device does a few seconds of work instead.

### How long until my app is up?

Usually a minute or two after your payment is in a block. Its hash rate takes longer to settle.

### Where do I get coin?

Hosts earn Hearth coin and sell it for Nexus coin in the app, under **Buy coin**. You need Nexus coin first, from anyone who has some.

## Hosting

### What do I earn?

Hearth coin: your price from each buyer, and 1,000 for each block you make on the market. See [What you earn](sell.md#what-you-earn).

### Can I turn it into money?

You can offer it for Nexus coin with `hearth sell-coin`. Nobody is obliged to buy it, and a sale can't be cancelled.

### Will it slow my machine down?

It keeps one processor core busy all the time, and the node uses memory and disk as chains grow. Run it on a machine you can spare that for.

### Do I have to open a port?

No. By default Hearth opens a free Cloudflare tunnel.

### Am I responsible for what I host?

It is served from your connection, so treat it that way. See [What you serve](sell.md#what-you-serve).

### What if I need to stop?

`hearth stop` closes your offer and finishes what is paid. `hearth stop --now` stops at once, and your buyers lose the rest of their time.

### Why would I burn coin?

A new host has no record. A burn shows buyers you have something at stake. See [Burns](burns.md).

## The network

### Is this on mainnet?

Yes. The market, `Nexus/hearth`, runs on Lattice mainnet. It opened on 24 December 2026, replacing an earlier one whose coin and orders did not carry over.

## Still have a question?

Ask on the [comments page](comments.md). You don't need an account or any coins.
