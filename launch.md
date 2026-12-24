---
title: Launch an app
---

{% include nav.html %}

# Launch an app

Give your app a chain of its own, hosted by people you pay by the day. You don't run a server or a node.

[Open the app](https://hearthnet.io/hearth/) and follow three steps.

See [a live app](https://hearthnet.io/demo.html) first, if you like.

**You need at least one host selling.** The market is new: check [who is selling now](https://hearthnet.io/hearth/#/hosts) first.

## Your account

Your account is a key kept in this browser. The app makes it the first time you need one. **Download it from [your account](https://hearthnet.io/hearth/#/wallet)**: clear your browser's data without a copy and its coin is gone. Anyone with the file can spend from it.

## 1. Describe your app

| Field | What it does |
|---|---|
| Name | Lowercase letters, digits and dashes, up to 40. Your chain is `Nexus/<name>`. |
| Who can write | One of the rules below. |
| Size | **Small app**: 20 kB blocks every 30 seconds. **Busy app**: 1 MB blocks every 5 seconds. Change any number under Advanced. |
| Coin your app starts with | Coin on your own chain, paid to you, for write fees. Default 21,000. |

**Rules are fixed at launch.** Changing them means launching a new chain.

| Rule | Who can write what |
|---|---|
| Anyone can write | Anyone can write, change or delete any key. |
| Each person edits only their own keys | Every key ends with its writer's address, and only that person can change it. |
| Append-only | Anyone can add a key. Nobody can change it after. |
| Upload your own | WebAssembly policy modules you built. |

Before you pay, the app checks that your chain can run: that its rules accept its first block, and that its blocks are large enough to hold it.

## 2. Choose hosts

The app lists hosts that take a chain your size, cheapest first, and picks two when two are selling. Each is paid separately. If one stops, the other keeps your app online.

For each host you see its price, the **hash rate it promises**, and its record: how the chains it runs now are doing against that promise. What the results mean:

| Result | Meaning |
|---|---|
| Promise kept | Its blocks show at least the hash rate promised, allowing for luck. |
| Below its promise | It got less than bad luck explains. |
| Warming up | A new chain starts with almost no difficulty. Wait for it to settle. |
| Too few blocks to tell | Not enough to judge yet. |
| No node serves it | Nobody could be found serving the chain. |

A good record is a sign, not proof. A host can lease chains from itself, and the node serving a chain could make up its blocks.

## 3. Pay and launch

Hosts are paid in Hearth coin, for whole periods, up front. If you have too little, **Launch buys it for you** with Nexus coin, from someone selling it, and never for more than the price you were shown. Before it pays, it checks the sale with other nodes.

You need Nexus coin for that. Anyone who has some can send it to your address.

Your time starts when your payment is in a block. The host then starts your chain, usually within a minute or two. If someone else's payment for the same name lands first, yours is refused and you pay nothing.

**There are no refunds.** If a host lets you down, don't renew with it.

## Use it

Your app's page gives you code to paste into any web page:

```js
const db = await connect({ chain: "Nexus/recipes", node });
await db.set("r/soup", recipe);
const soup = await db.get("r/soup");
```

Host that page anywhere static. Visitors' browsers read and write directly.

A host's address can change, for example when it restarts. The code tries the addresses it was given first. If they don't answer, it asks the network who serves your app now.

**Code copied before Hearth 4.0.1 stops working** when your host's address changes, or when your chain passes 2,000 blocks. Copy it again.

Writes pay a small fee in your chain's coin. A visitor with none can pay with a few seconds of their device's work instead, if you add a host's sponsor as `sponsors`.

**Give two or more nodes of different operators when you can.** A value then shows only when two agree. One node alone could show old or made-up data.

## Keep it running

On your app's page, choose how many periods and press **Pay for more**. Anyone can pay for more time, not only you. It says "Paid" once the payment is in a block.

**When paid time ends, the host stops and deletes your chain.** It waits about 20 market blocks first, roughly 20 minutes. Keep your own copy of anything you can't lose, or run a node that hosts your chain too.

## Settings

Add these to the app's address:

| Parameter | What it sets |
|---|---|
| `?node=` | The node it reads from and sends to. Use your own to trust nobody else's. |
| `?entry=` | A Nexus node it asks where the market is hosted. Default `https://rpc.lattice.build`. |
| `?market=` and `?genesis=` | Another market, and its first block. |
| `?sponsor=` | A sponsor that pays out Nexus coin for work. |
