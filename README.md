# Closest Second Wins — Lighter EVM Devnet Edition

Built by Joshua.

Closest Second Wins on the Lighter EVM devnet (built with Axiom on OpenVM):
players bid devnet ETH and commit to a guessed second of the day, the
creator commits to the secret target second, everyone reveals, and the
closest guess wins the whole pot.

## Rules

- Each player chooses their own bid, minimum **0.01 devnet ETH**.
- **Duel** = 2 players. **Open** = up to 20 players (creator sets the cap).
- Closest guess to the secret target second wins the **whole pot**.
- **Tie** = tied players face off in a tie-breaker leg: same pot, new
  secret, no new bid.
- Guesses are commit–reveal (Lighter EVM state is public), so nobody can
  copy or react to another player's guess, and the creator cannot move
  the target after seeing the guesses.

## Commitment format (shared with the OpenVM proof)

Player commitments use the exact encoding of the OpenVM winner-proof guest
in [openvm-closest-second-proof](https://github.com/Joshua9949/openvm-closest-second-proof),
so a finished round's commitments can be fed straight into that guest to
prove the winner was picked correctly without revealing losing guesses:

```
sha256("closest-second-wins/commitment/v1"
       || round_id:u64le || player_index:u32le || guess:u32le
       || bid_wei:u64le || salt:bytes32)
```

Tie-breaker legs use `effective_round_id = round_id | (leg << 32)` in the
same encoding (the guest takes `round_id` as an arbitrary `u64`), which
also stops leg-0 commitments being replayed in a later leg. The creator's
secret commitment is
`sha256("closest-second-wins/secret/v1" || effective_round_id:u64le || target:u32le || salt:bytes32)`.
The contract exposes `computeCommitment` / `computeSecretCommitment`
helpers, and a test pins the encoding to an independently computed vector.

## Liveness / refunds

- Secret never revealed, or nobody reveals a guess → after the reveal
  deadline anyone can call `settle` and every bid is refunded.
- A player who does not reveal while others do forfeits their bid to the
  pot — revealing is the dominant move.
- Tie-breaker never started → after its deadline anyone can call
  `refundStalledTie` and the tied players split the whole pot (eliminated players stay eliminated). The creator cannot join their own round.
- Known simplification: the commitment binds the join-order player index,
  so joining in the same block as another player can shift your index and
  break your reveal. Check your index in the `PlayerJoined` event. A
  production version would bind the player address instead.

## Lighter Core integration

`coreAssetPrice(assetId)` reads a margin-enabled asset's USD index price
synchronously from Lighter Core through the `READ_CORE` precompile
(`0x6600000000000000000000000000000000000000`, selector `0x000B`), per
[docs.lighter.xyz](https://docs.lighter.xyz/evm/interop/reading-core-from-evm.md).
Verified live against the devnet RPC before deployment (asset 1 returned a
price; asset 3 returned exactly 1,000,000 = $1.00 in 10^-6 USD units).
On a local chain without the precompile it returns `(false, 0)`.

## Network (official docs, checked 2026-12-22)

- Chain ID `19529`, 1-second blocks, max block gas 17,000,000
- RPC: `https://evm-rpc.devnet.lighterevm.axiom.xyz`
- Explorer: `https://evm-explorer.devnet.lighterevm.axiom.xyz`
- Faucet: `https://faucet.devnet.lighterevm.axiom.xyz` — `evm-eth` gives
  0.01 ETH per claim, Turnstile verification required
- Plain transfers need more than 21,000 gas (pubdata budget derives from
  the gas limit); the play script uses 30,000 for transfers

Source: [Chain Info](https://docs.lighter.xyz/evm/chain-info.md) and
[Getting Started](https://docs.lighter.xyz/evm/getting-started.md).

## Run it

```bash
forge test                      # 10 tests: duel, open, tie->tie-breaker,
                                # low bid, bad reveal, timeout refund,
                                # forfeit, stalled tie, READ_CORE, vector
bash script/deploy-and-play.sh  # deploy + one full Duel round on devnet
                                # (needs .env throwaway wallets, faucet-funded)
```

## Live deployment (2026-12-28, after devnet reset)

The devnet reset and wiped the first deployment (below), so the contract
was redeployed and a full Duel round replayed on 2026-12-28. Same
deployer wallet at nonce 0 with identical calls reproduced the exact
same contract address and tx hashes. Source verified on the explorer
(Blockscout "Pass - Verified"):

- Contract: [`0xb997aaa3423d5c57989832b843191e74dd6f26e3`](https://evm-explorer.devnet.lighterevm.axiom.xyz/address/0xb997aaa3423d5c57989832b843191e74dd6f26e3)
- Deploy tx: `0xd621d36b8f4098ee2025d372bf01148fdb94cd6936696cd37d56d7c3dd8eef0f`
  (block 418638)
- One full Duel round played (round 1): both players bid 0.01 ETH,
  guesses 43190 vs 43260 against secret 43200, closest (43190) won the
  0.02 ETH pot. Settle tx:
  `0x41396d0a1046b2d663ca097e157d94d4eb537f9c9ea74ae250796871b4a1181a`
- `coreAssetPrice(1)` on the deployed contract returned a live Lighter
  Core index price via READ_CORE; `coreAssetPrice(3)` returned $1.00.
- Full tx list and balances: [STATE.md](STATE.md). Devnet can reset
  again, so this deployment may disappear too.

## First deployment (2026-12-22, wiped by devnet reset)

Originally deployed and played 2026-12-22 at the same contract address
with the same tx hashes as above (deterministic replay after the reset).
That chain state was wiped by the devnet reset found 2026-12-28 — the
2026-12-28 deployment above is the live one.

## Honest limits

- **Devnet only.** The devnet uses mocked ZK proofs for L1 finalization,
  settles to a private L1, and can reset — balances and contracts can
  disappear. Never send real funds to these addresses or this contract.
- Throwaway wallets only; keys live in a local `.env` (chmod 600), never
  committed.
- No on-chain OpenVM verifier yet: the guest proof is generated and
  verified off-chain (see the proof repo). EVM proof setup needs ~70 GB
  of memory, which this machine does not have.
