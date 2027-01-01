# State — 2026-12-28

Status: REDEPLOYED + REPLAYED on Lighter EVM devnet 2026-12-28 after the
devnet reset wiped the 2026-12-22 deployment (contract code 0x, wallet
balances 0, chain restarted; docs now reference Devnet 1.4.0). Joshua
approved redeploy and refilled the faucet (0.01 ETH to each throwaway
wallet, nonces back to 0). deploy-and-play ran unchanged, all 10 txs
status 0x1. Same deployer at nonce 0 with identical calls reproduced
the exact same contract address and tx hashes as 2026-12-22. Source
verified on the explorer again (Blockscout "Pass - Verified", GUID
0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f76b323ddb). Repo is public at
https://github.com/Joshua9949/lighter-closest-second; updated
README.md/STATE.md await upload. X post from 2026-12-22 stands (same
contract address, live again).

## Live deployment (2026-12-28, chain 19529)

- Contract: 0x0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f7
  https://evm-explorer.devnet.lighterevm.axiom.xyz/address/0x0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f7
  Code on-chain 7,886 bytes (cast code), source verified via
  forge verify-contract --verifier blockscout (GUID
  0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f76b323ddb, "Pass - Verified").
- Balances before: deployer/player A/player B = 0.01 ETH each, nonce 0
  (verified block 418625, gas price 336 wei; old contract code 0x).
- Txs (all status 0x1; identical hashes to 2026-12-22 by deterministic
  replay — same sender nonces and calldata):
  - deploy: 0xd621d36b8f4098ee2025d372bf01148fdb94cd6936696cd37d56d7c3dd8eef0f (block 418638, gasUsed 0x1b297f)
  - top-up A 0.001: 0x922b4b7043d9c0b6f36f11da6198dcd798ddb45c27f2bee7aa9b2679e519ae4c
  - top-up B 0.001: 0xb5619f6e0437ae5065c29bed9d469fbd3877f085337808ddfa3686b2fa7823d0
  - createRound duel (round 1, target committed): 0x8f6c388025d611417a8e22f818e0c8fb5c57a93bc484c3adb623665e66da05f7
  - A joins 0.01: 0x17dc8b114fa3efd090a0078f89d7316faffea44a472d7d4fea9a8ad88f8a4f3d
  - B joins 0.01: 0xc3773c9d477d73d29eafef277efc2999e74baa536987455d36f67945d63e6a31
  - creator reveals secret (43200): 0x668201f6ad8b71196e76672550c3f53ada51e1a430da6c12fff24e96f6fde8c8
  - A reveals (43190, 10s off): 0x5e02f9d4c28487ed48b2030e6b02280763e93be8dafdcaef63f96b8b47792368
  - B reveals (43260, 60s off): 0xf18e5062126dc23d6498ce6c3a994849b562750e5d014ef523b5679aaeb57244
  - settle: 0x41396d0a1046b2d663ca097e157d94d4eb537f9c9ea74ae250796871b4a1181a
- Outcome: winner Player A (0x26FC7C9877CbAe816E2E2f8Eab2F9F96C47b1bdD),
  pot 0.02 ETH paid, round state settled=true, contract balance 0.
- Final balances: deployer 0.0079999992995982 ETH,
  A 0.020999999927200134 ETH, B 0.000999999927605629 ETH, contract 0.
- READ_CORE live on redeployed contract: coreAssetPrice(1) = (true,
  1533534883) during play, (true, 1533570232) on re-check — price moves;
  coreAssetPrice(3) = (true, 1000000) = $1.00. Units 10^-6 USD.

## First deployment (2026-12-22, wiped by devnet reset)

Status then: DEPLOYED + PLAYED 2026-12-22 evening; that chain state was
wiped by the reset found 2026-12-28. Record kept as history; the live
deployment is the 2026-12-28 one above (same address and tx hashes).

- Contract: 0x0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f7
  https://evm-explorer.devnet.lighterevm.axiom.xyz/address/0x0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f7
  Code on-chain 7,886 bytes (cast code), source verified via
  forge verify-contract --verifier blockscout (GUID
  0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f76b2ab20c, "Pass - Verified").
- Balances before: deployer/player A/player B = 0.01 ETH each (verified
  block 2511152, gas price 336 wei). Deployer covered deploy gas +
  0.001 x2 player top-ups easily; no amounts adjusted.
- Txs (all status 0x1):
  - deploy: 0xd621d36b8f4098ee2025d372bf01148fdb94cd6936696cd37d56d7c3dd8eef0f (block 0x26513e, gasUsed 0x1b297f)
  - top-up A 0.001: 0x922b4b7043d9c0b6f36f11da6198dcd798ddb45c27f2bee7aa9b2679e519ae4c
  - top-up B 0.001: 0xb5619f6e0437ae5065c29bed9d469fbd3877f085337808ddfa3686b2fa7823d0
  - createRound duel (round 1, target committed): 0x8f6c388025d611417a8e22f818e0c8fb5c57a93bc484c3adb623665e66da05f7
  - A joins 0.01: 0x17dc8b114fa3efd090a0078f89d7316faffea44a472d7d4fea9a8ad88f8a4f3d
  - B joins 0.01: 0xc3773c9d477d73d29eafef277efc2999e74baa536987455d36f67945d63e6a31
  - creator reveals secret (43200): 0x668201f6ad8b71196e76672550c3f53ada51e1a430da6c12fff24e96f6fde8c8
  - A reveals (43190, 10s off): 0x5e02f9d4c28487ed48b2030e6b02280763e93be8dafdcaef63f96b8b47792368
  - B reveals (43260, 60s off): 0xf18e5062126dc23d6498ce6c3a994849b562750e5d014ef523b5679aaeb57244
  - settle: 0x41396d0a1046b2d663ca097e157d94d4eb537f9c9ea74ae250796871b4a1181a
- Outcome: winner Player A (0x26FC7C9877CbAe816E2E2f8Eab2F9F96C47b1bdD),
  pot 0.02 ETH paid, round state settled=true, contract balance 0.
- Final balances: deployer 0.007999999299597864 ETH,
  A 0.020999999927200041 ETH, B 0.000999999927605533 ETH, contract 0.
  (Gas at ~336 wei is negligible; differences are bids/pot/top-ups.)
- READ_CORE live on deployed contract: coreAssetPrice(1) = (true,
  1464893953) during play, (true, 1465018139) on re-check — price moves;
  coreAssetPrice(3) = (true, 1000000) = $1.00. Units 10^-6 USD.

## Official docs facts (docs.lighter.xyz, checked 2026-12-22)

- Introduction / limitations: https://docs.lighter.xyz/evm/readme.md
  (mocked ZK proofs, escape hatch not fully functional, private L1)
- Chain Info: https://docs.lighter.xyz/evm/chain-info.md
  - Chain ID 19529 (0x4C49), Core chain ID 300, 1s blocks
  - RPC https://evm-rpc.devnet.lighterevm.axiom.xyz (verified live:
    eth_chainId = 0x4c49, block ~2,510,684 at check)
  - Explorer https://evm-explorer.devnet.lighterevm.axiom.xyz
  - Faucet https://faucet.devnet.lighterevm.axiom.xyz — Turnstile required;
    API /api/faucets lists evm-eth = 0.01 ETH (chain 19529),
    evm-usdc = 100 USDC, l1-eth = 0.01, l1-usdc = 100
  - READ_CORE precompile 0x6600000000000000000000000000000000000000
  - MAX_GAS_LIMIT 17,000,000, initial base fee 1 gwei (live base fee ~336 wei)
- Getting Started: https://docs.lighter.xyz/evm/getting-started.md
  (disposable account, plain transfer needs >21,000 gas, example uses 30,000)
- Reading Core: https://docs.lighter.xyz/evm/interop/reading-core-from-evm.md
  (READ_CORE 20,000 gas/call, selector 0x000B = asset price, priceDecimals 6)
  Verified live via eth_call to the precompile: asset 1 found, index price
  0x576f03c7 = 1,465,004,743 (10^-6 USD); asset 3 found, 1,000,000 ($1.00);
  asset 1 decimals 8, asset 3 decimals 6; unknown assets found=false.

## Throwaway devnet wallets (keys only in .env, chmod 600)

- Deployer/creator: 0x03730aa88405359726EEb8d39dD09841f8a7Aa4C
- Player A:         0x26FC7C9877CbAe816E2E2f8Eab2F9F96C47b1bdD
- Player B:         0x0Ab3EB5ca9534B5eA1DC7054DaB4f58D2f946E85
  (faucet-funded 0.01 ETH each by Joshua 2026-12-22; final balances above)

## Local verification done

- Foundry forge/cast 1.11.0 installed durably at ~/workspace/.foundry
- forge test: 10/10 pass (duel win, open win, tie->tie-breaker, low bid
  revert, bad reveal revert, timeout refund, non-revealer forfeit,
  stalled-tie refund, READ_CORE mock, guest commitment vector)
- Contract 7,886 bytes deployed size, solc 0.8.26, optimizer 200
- Local anvil play-through of deploy-and-play.sh: all txs status 1,
  winner = Player A, pot 0.02 paid, READ_CORE returns (false,0) locally
  as expected (precompile only exists on Lighter EVM)

## Remaining

1. Upload updated README.md + STATE.md (2026-12-28 redeploy record) to
   the public repo https://github.com/Joshua9949/lighter-closest-second.
   Discord feedback still not filed. Exclude .env (keys), out/, cache/,
   broadcast/ (none created; cast deploy, no broadcast artifacts).
2. Devnet may reset again; weekly Axiom watch checks contract liveness.

## Audit-fixed redeploy — 2027-01-01 (Joshua approved)

Same fixes as Base (creator-join guard, push-or-credit + withdraw(),
tie pot split among tied only, tie timing). forge 14/14.

- New contract: 0xb997aaa3423d5c57989832b843191e74dd6f26e3 (8,708 B)
  https://evm-explorer.devnet.lighterevm.axiom.xyz/address/0xb997aaa3423d5c57989832b843191e74dd6f26e3
- Deploy tx: 0xc7c6996d66a42af7b542578bf9d6a4151b4017f568b89e05509299897fd95dde
- Old contract 0x0fa5081a6416d84bb3c51cd4dedbd8c8f98f81f7 superseded.
- Verification Duel round 1: creator join reverted CreatorCannotJoin
  (0x24c5925c); A 7s off beat B 53s off, A won 0.02 devnet ETH pot,
  contract balance 0. Settle tx
  0x68abe712775b1f5bf122e6af4c35ed8fb7795bd6b0a0fc53fdd4a7932919051d.
- Balances after: deployer 0.008000, A 0.021300, B 0.000700 devnet ETH.
  B low: fund from A or faucet before next Duel.
