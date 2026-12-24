---
title: Blocks and mining
---

{% include nav.html %}

# Blocks and mining

Who makes a hosted chain's blocks, and who gets paid for them.

## Hosts mine everything they host

`hearth sell` mines all the time, on one processor core. One hash works for every chain your node hosts at once, so each chain gets your full hash rate, however many you host. Each chain's difficulty then settles where that rate makes its blocks on time.

A chain with almost no difficulty, such as a new one, could take all the miner's time by finding a block with nearly every hash. So the miner looks for at most about 20 blocks a second.

## New chains warm up

A new chain starts with almost no difficulty, and each block raises it by less than 1%. Its first few thousand blocks come quickly and prove little. Until they slow to near their intended pace, the app says the chain is **warming up**.

## Rewards

Every block pays the host's sponsor's key, on every chain. The sponsor uses it to pay visitors' write fees. Move what is left over to your seller's key with [`hearth sweep`](cli.md#hearth-sweep).

A block on the market pays 1,000 Hearth coin. A block on a hosted chain pays that chain's own coin.

## Anyone can mine

A hosted chain is open to any miner, for its block rewards. That counts toward the hash rate its host promised, because what protects a chain is its total hash rate, not whose it is.

## Checking a host

See [Promised, and got](how-it-works.md#promised-and-got).
