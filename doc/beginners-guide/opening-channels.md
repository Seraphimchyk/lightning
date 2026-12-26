---
title: Opening channels
slug: opening-channels
privacy:
  view: public
---
First you need to transfer some funds to `lightningd` so that it can open a channel:

```shell
# Returns an address <address>
lightning-cli newaddr
```



`lightningd` will register the funds once the transaction is confirmed.

Alternatively you can generate a taproot address should your source of funds support it:

```shell
# Return a taproot address
lightning-cli newaddr p2tr
```



Confirm `lightningd` got funds by:

```shell
# Returns an array of on-chain funds.
lightning-cli listfunds
```



Once `lightningd` has funds, we can connect to a node and open a channel. Let's assume the **remote** node is accepting connections at `<ip>` (and optional `<port>`, if not 9735) and has the node ID `<node_id>`:

```shell
lightning-cli connect <node_id> <ip> [<port>]
lightning-cli fundchannel <node_id> <amount_in_satoshis>
```



This opens a connection and, on top of that connection, then opens a channel. 

The funding transaction needs 3 confirmations in order for the channel to be usable, and 6 to be announced for others to use.

You can check the status of the channel using `lightning-cli listpeerchannels`, which returns each channel's `funding_txid`, `short_channel_id` (once locked in), and `state`. While waiting for lockin, `state` starts as `CHANNELD_AWAITING_LOCKIN` and moves to `CHANNELD_NORMAL` after 3 confirmations (1 on testnet). After 6 confirmations, you can pass the channel's `short_channel_id` to `lightning-cli listchannels <short_channel_id>` to verify that the `public` field is `true`.

While waiting for confirmations, you can check the funding transaction locally with `bitcoin-cli gettransaction <funding_txid>` (using the `txid` returned by `fundchannel` or `funding_txid` from `listpeerchannels`). Optionally, to cross-check propagation or confirmation counts from an external view, look up the `funding_txid` in a public Bitcoin block explorer; [Chain.Love](https://bitcoin.chain.love/toolbox/explorers) lists Bitcoin explorers by network (`mainnet` and `testnet`), search capabilities, and APIs.
