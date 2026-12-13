# Bitcoin and Ethereum: two replicated state machines with no membership list

Source read: `bitcoin/bitcoin` at `ed3d34b` (2026-11-03; blobless sparse clone of `src/primitives`,
`src/consensus`, `src/script`, `src/kernel`, `src/node`, `src/policy`, `validation.cpp`, `pow.cpp`,
`coins.h`, `txmempool.cpp`, `net_processing.cpp`, `blockencodings.*`, `chain.*`, `txdb.cpp`);
`ethereum/go-ethereum` at `0d06140` (2026-11-03; sparse: `core/vm`, `core/state`, `core/types`, `trie`,
`triedb`, `eth/protocols`, `eth/catalyst`, `consensus/beacon`, `params`); `ethereum/consensus-specs` at
`204fb4a` (`specs/phase0/beacon-chain.md` and `fork-choice.md`, plus `configs/mainnet.yaml`); and the
[Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf) (Nakamoto, 2008). I did not read the Ethereum
yellow paper or the Gasper paper ([arXiv 2003.03052](https://arxiv.org/abs/2003.03052)) for this note.
The proof-of-stake parts come from the executable consensus specs, which are the reference.
Experiments: **Bitcoin Core v32.1.0** prebuilt release (`bitcoind` is 17.9 MB; the tarball's sha256
matched `SHA256SUMS`, but I did not check the GPG signatures), two `-regtest` nodes on loopback;
**geth 1.17.10-stable** (`1df30b18`, go1.27.3) prebuilt, in `--dev` mode (single node, simulated
beacon); Python 3.11.6 with `hashlib` and **pycryptodome 4.3.0** (for Keccak-256); and real mainnet
headers, txids and transactions fetched with `curl` from the `mempool.space` REST API. I synced no
node. The VM is 1 CPU shared with other jobs, so the hash rates below are rough.

## What it is

Bitcoin and Ethereum are both **replicated state machines**. That is the same idea as Raft in
[16-raft-etcd.md](16-raft-etcd.md): every node applies the same ordered log of commands to the same
start state, so every node ends with the same state. The difference is in who may append to the log.

- In Raft, the members are a fixed list known to everyone. A leader gets votes from a majority of
  that list, and a committed entry is final.
- In Bitcoin, anyone may join or leave without asking anyone. No member list exists to count a
  majority from. So the "vote" is **computation**: the log (the chain of blocks) that has the most
  proof-of-work wins. The whitepaper says it directly: "Proof-of-work is essentially
  one-CPU-one-vote. The majority decision is represented by the longest chain, which has the greatest
  proof-of-work effort invested in it." Agreement is **probabilistic**: a block gets harder to revert
  as more blocks are built on it, but no moment exists after which reverting it is impossible.
- Ethereum began like Bitcoin. Since the Merge (September 2022) it uses **proof of stake**. The voters
  are again a known list, the validators who locked up ETH, but the list changes and has hundreds of
  thousands of entries. Ethereum uses a GHOST-style fork choice for liveness and adds a BFT-style
  finality gadget (Casper FFG) on top. Agreement is probabilistic first and then, after two
  epochs, **final** (unless one third of the stake is willing to be destroyed).

The two systems store different state:

| | Bitcoin | Ethereum |
|---|---|---|
| State | the set of **unspent transaction outputs** (UTXOs), ~"which coins exist and who can spend them" | a map **address → account** (nonce, balance, code hash, storage root) |
| Program | a small, non-Turing-complete **Script** per output, run to check a spend | a full **EVM** program per contract, run on every call, metered by **gas** |
| State commitment in the header | none (only the transactions' Merkle root) | `stateRoot`: root of a **Merkle Patricia trie** over all accounts |
| Consensus | proof of work, most-work chain | proof of stake: LMD-GHOST + Casper FFG |
| Block interval | 10 min target | 12 s slots |
| One node = | one process (`bitcoind`) | two processes: an execution client (geth) and a consensus client |

Analogy: Bitcoin is a ledger of banknotes, where each note says how it may be spent. Ethereum is a bank
database of accounts plus a programmable machine. Both keep a "hash of everything" in a chain of
headers, so a single 32-byte hash pins the whole history. That is the content-addressed DAG idea
from [03-git.md](03-git.md).

```mermaid
flowchart TD
    subgraph btc["Bitcoin Core: one process"]
        direction TB
        p2p1["P2P: headers, compact blocks, tx relay<br/>net_processing.cpp"] --> val["validation.cpp<br/>CheckBlock, ConnectBlock, ActivateBestChain"]
        p2p1 --> mp["Mempool<br/>txmempool.cpp, cluster TxGraph"]
        val --> script["Script interpreter<br/>script/interpreter.cpp"]
        val --> coins["UTXO set (chainstate)<br/>CCoinsViewCache over LevelDB"]
    end
    subgraph eth["Ethereum node: two processes"]
        direction TB
        cl["Consensus client (Prysm, Lighthouse, ...)<br/>slots, attestations, LMD-GHOST, FFG"] -- "Engine API:<br/>newPayload, forkchoiceUpdated" --> el["Execution client: geth<br/>eth/catalyst/api.go"]
        el --> evm["EVM<br/>core/vm"]
        el --> st["StateDB + Merkle Patricia trie<br/>core/state, trie"]
        st --> peb["Pebble key-value store"]
    end
    btc ~~~ eth
```

## 1. Bitcoin blocks: the 80-byte header, the Merkle root, proof of work

A block is a header plus a list of transactions. The header (`primitives/block.h:26`) is six fields
and nothing else:

```cpp
class CBlockHeader
{
public:
    // header
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;
    uint32_t nBits;
    uint32_t nNonce;
```

4 + 32 + 32 + 4 + 4 + 4 = **80 bytes**. The block's identity is `SHA256(SHA256(header))`. Each
header contains the previous block's hash, so the headers form a hash chain. Changing an old block
changes its hash, which breaks the `hashPrevBlock` link in the next header, and so on to the tip.
`hashMerkleRoot` commits to the transactions. Light clients use this. The whitepaper's §7 says
"A block header with no transactions would be about 80 bytes... 80 bytes * 6 * 24 * 365 = 4.2MB per
year". A light client keeps only the headers, and for one transaction it gets a Merkle branch of
log2(n) hashes (§8, "Simplified Payment Verification").

The Merkle tree is computed in `consensus/merkle.cpp:51`, `ComputeMerkleRoot`:

```cpp
        if (hashes.size() & 1) {
            hashes.push_back(hashes.back());
        }
        SHA256D64(hashes[0].begin(), hashes[0].begin(), hashes.size() / 2);
        hashes.resize(hashes.size() / 2);
```

An odd level duplicates its last hash. The comment above it warns that this design is a flaw
(CVE-2012-2459): `[1,2,3,4,5,6]` and `[1,2,3,4,5,6,5,6]` give the same root. The fix is the
`mutated` flag: a block in which two equal hashes are paired is treated as having a bad Merkle root.
The leaves are **txids**, which hash the transaction *without* witness data (`TX_NO_WITNESS` in
`primitives/transaction.cpp:83`). SegWit's witness data is committed separately (see §4).

**Proof of work** is one comparison. `CheckProofOfWorkImpl` (`pow.cpp:161`) expands `nBits` into
a 256-bit target and checks `if (UintToArith256(hash) > bnTarget) return false;`. `nBits` is a
"compact" float: one exponent byte and a 3-byte mantissa, so `target = mantissa * 256^(exponent-3)`.
The easiest target ever allowed is `powLimit = 00000000ffff...` (`kernel/chainparams.cpp:126`).
"Difficulty" is defined as `powLimit_target / target`.

```mermaid
flowchart TD
    subgraph hdr["Block header, 80 bytes, hashed twice with SHA-256"]
        v["nVersion 4 B"] --- prev["hashPrevBlock 32 B"] --- mr["hashMerkleRoot 32 B"] --- tm["nTime 4 B"] --- bits["nBits 4 B<br/>compact target"] --- nonce["nNonce 4 B<br/>what miners vary"]
    end
    prev -. "= hash of the previous header" .-> older["previous block"]
    mr --> h0123["H(H01 + H23)"]
    h0123 --> h01["H01 = SHA256d(txid0 + txid1)"]
    h0123 --> h23["H23 = SHA256d(txid2 + txid3)"]
    h01 --> t0["txid 0: coinbase"]
    h01 --> t1["txid 1"]
    h23 --> t2["txid 2"]
    h23 --> t3["txid 3"]
```

### Experiment: hash real headers, check PoW, rebuild a Merkle root

I fetched the genesis header and the header of the tip at the time, block **974,446**, as 160 hex
characters each. I parsed them in Python (little-endian fields, hashes byte-reversed for display)
and hashed them:

```
== genesis: 80 bytes
  version  0x1
  prev     0000000000000000000000000000000000000000000000000000000000000000
  merkle   4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b
  time     1231006505
  bits     0x1d00ffff
  nonce    2083236893
  hash     000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f
  target   00000000ffff0000000000000000000000000000000000000000000000000000
  hash<=target: True   leading zero bits in hash: 43
  difficulty = powlimit/target = 1.0   expected hashes = 2^256/(target+1) = 4.295e+09
== recent: 80 bytes
  version  0x239bc000
  prev     00000000000000000000bde0370fd6b1e37ea46e6d7084214414d2a88da1757a
  merkle   e70f99b088de211d5f501a30bd741c6e3d6928819b045ddb947306a1da3ea172
  time     1793744403
  bits     0x1701e5ac
  nonce    2658016123
  hash     00000000000000000000c6c41b3d8826f508831f1952fb0a400c1770f50310c5
  target   00000000000000000001e5ac0000000000000000000000000000000000000000
  hash<=target: True   leading zero bits in hash: 80
  difficulty = powlimit/target = 148,364,561,003,867.4   expected hashes = 2^256/(target+1) = 6.372e+23
```

The genesis hash and Merkle root match the values that `kernel/chainparams.cpp:160-161` asserts. The
nonce `2083236893` and the time `1231006505` are the arguments to `CreateGenesisBlock` on line 158.
The recent block's difficulty, **148.4 trillion**, matches the explorer's `difficulty` field to the
decimal. "Expected hashes" is the same formula Bitcoin Core uses for a block's *work*, in
`GetBitsProof` (`chain.cpp:120`): `(~bnTarget / (bnTarget + 1)) + 1`, which is 2^256/(target+1).
At one block per 600 s, 6.37e23 hashes per block works out to about **1.06e21 hashes/s** for the
whole network. That is my inference from the difficulty; no network measures its hash rate directly.

The recent block has **3,338 transactions**. Its 3,338 txids hash up to the header's Merkle root in
**12 levels**, in 5.3 ms of Python:

```
== merkle: 3338 txids, 12 levels, computed e70f99b088de211d5f501a30bd741c6e3d6928819b045ddb947306a1da3ea172
   header has  e70f99b088de211d5f501a30bd741c6e3d6928819b045ddb947306a1da3ea172  match=True  (5.3 ms)
```

So a light client proving one of those 3,338 transactions needs 12 × 32 = 384 bytes of Merkle branch
plus the 80-byte header.

### Experiment: mine a toy block

To mine, change the nonce, rehash, and repeat until the hash is below the target. I set the target
to 2^(256−k) for small k, so the expected number of attempts is 2^k. For each k I ran several puzzles
(changing `nTime` gives a new puzzle):

```
== toy mining (expected attempts = 2^k)
  k= 8  expected      256  attempts [582, 141, 159, 325, 320]  mean 305  rate 463 kH/s
  k=12  expected     4096  attempts [2469, 4920, 4008, 66, 150]  mean 2,323  rate 462 kH/s
  k=16  expected    65536  attempts [145494, 100901, 97393, 12474, 34437]  mean 78,140  rate 508 kH/s
  k=20  expected  1048576  attempts [1163797, 2392521]  mean 1,778,159  rate 627 kH/s
```

```mermaid
xychart-beta
    title "Toy mining: bars = log2(measured mean attempts), line = k (expected log2)"
    x-axis "required leading zero bits k" ["8", "12", "16", "20"]
    y-axis "log2(attempts)" 0 --> 22
    bar [8.25, 11.18, 16.25, 20.76]
    line [8, 12, 16, 20]
```

Each extra zero bit doubles the expected work. The spread between runs is large: at k=12, one run
took 66 attempts and another 4,920. The number of attempts is geometrically distributed, so the time
to the next block is **memoryless**. A miner who has hashed for 9 minutes is no closer to a block
than one who just started. That is why block times are exponential (mean 10 min) and why two miners
sometimes find blocks seconds apart, which causes a fork. Python manages about 0.5 million double
SHA-256s per second. The network, by the estimate above, does about 2 × 10^15 times that.

## 2. Difficulty retargeting, the most-work chain, reorgs, and compact blocks

### Retargeting every 2016 blocks

`GetNextWorkRequired` (`pow.cpp:14`) changes the target only when `(height+1) % 2016 == 0`.
`DifficultyAdjustmentInterval()` is `nPowTargetTimespan / nPowTargetSpacing` = two weeks / 10
minutes = 2016 (`consensus/params.h:130`, `kernel/chainparams.cpp:127-128`). Then
`CalculateNextWorkRequired` (`pow.cpp:50`) does:

```cpp
    int64_t nActualTimespan = pindexLast->GetBlockTime() - nFirstBlockTime;
    if (nActualTimespan < params.nPowTargetTimespan/4)
        nActualTimespan = params.nPowTargetTimespan/4;
    if (nActualTimespan > params.nPowTargetTimespan*4)
        nActualTimespan = params.nPowTargetTimespan*4;
    ...
    bnNew *= nActualTimespan;
    bnNew /= params.nPowTargetTimespan;
```

The new target is the old target times "how long the last 2016 blocks took / two weeks", with the
change limited to a factor of 4 either way. The first block of the window is `nHeight - 2015`, so the
timespan covers 2015 block intervals, not 2016. This off-by-one goes back to the first release, and
fixing it would need a hard fork.

**Experiment.** The last retarget before the tip was at height 973,728 (= 483 × 2016). I fetched the
headers of blocks 971,712, 973,727 and 973,728 and redid the computation in Python:

```
period 971712..973727: actual 1146119 s = 13.27 days (target 14 days), mean block 568.8 s
old nBits 0x17020093  computed new nBits 0x1701e5ac  actual block 973728 nBits 0x1701e5ac  match=True
difficulty change: 1.0554x
```

The blocks came 5% too fast (568.8 s mean), so the target went down by the same factor and the
difficulty went up 5.5%. My result matches block 973,728's `nBits` bit for bit.

### The most-work chain, not the longest

The whitepaper says "longest chain". The code says **most cumulative work**. Each `CBlockIndex` stores
`nChainWork` (`chain.h:118`), the sum of `GetBlockProof` over all its ancestors. The set of candidate
tips is sorted by `CBlockIndexWorkComparator` (`node/blockstorage.cpp:174`):

```cpp
    // First sort by most total work, ...
    if (pa->nChainWork > pb->nChainWork) return false;
    if (pa->nChainWork < pb->nChainWork) return true;

    // ... then by earliest activatable time, ...
    if (pa->nSequenceId < pb->nSequenceId) return false;
```

On a tie the node keeps the block it saw first, as §5 of the whitepaper describes. Counting work
instead of blocks matters: an attacker could otherwise build a long chain of low-difficulty blocks.

`ActivateBestChain` (`validation.cpp:3404`) loops over `FindMostWorkChain` (`:3199`) and
`ActivateBestChainStep` (`:3272`). One step finds the fork point, calls `DisconnectTip` until the
active tip is the fork point, then calls `ConnectTip` on the new branch's blocks in batches of 32. A
**reorg** is nothing special. It is the normal path, with a non-empty "disconnect" phase. The
transactions from disconnected blocks go to a `DisconnectedBlockTransactions` pool and from there
back into the mempool (`MaybeUpdateMempoolForReorg`).

### Experiment: cause a reorg between two regtest nodes

Regtest is Bitcoin with the minimum difficulty (`nBits 0x207fffff`, so every second hash wins) and
mining on request. I started two `bitcoind -regtest` nodes, connected them, mined 101 blocks (coinbase
outputs can be spent only after 100 confirmations, `COINBASE_MATURITY = 100` in
`consensus/consensus.h:19`), and sent a transaction. Then I cut the link. Node A sent another
transaction (TX2) and mined 2 blocks containing it. Node B mined 3 blocks. Then I reconnected them:

```
fork: a tip 104 4db1b253599de0a5  b tip 105 542a162145ed4516
a chainwork 00000000...00d2  b chainwork 00000000...00d4
TX2 confirmations on a before reorg: 2
after reconnect: a tip 105 542a162145ed4516  b tip 105
{"height":105,"hash":"542a162145ed...","branchlen":0,"status":"active"}
{"height":104,"hash":"4db1b253599d...","branchlen":2,"status":"valid-fork"}
TX2 after reorg: confirmations 0  in a mempool: true
TX2 after one more block: confirmations 1
```

A regtest block is worth 2 units of work (target ≈ 2^255, so 2^256/(2^255+1) rounds to 2). The chain
work values are 0xd2 = 210 = 105 blocks × 2 for A (heights 0-104) and 0xd4 = 212 for B. B has
more work, so A switched. Node A's `debug.log` shows the walk back and forward:

```
UpdateTip: new best=24f40420... height=103 ... progress=0
UpdateTip: new best=04a8d36f... height=102 ... progress=0
UpdateTip: new best=07d1f86a... height=103 ... progress=0
UpdateTip: new best=5dcadedd... height=104 ... progress=0
UpdateTip: new best=542a1621... height=105 ... progress=1
```

TX2 went from **2 confirmations to 0** and back into the mempool. That is exactly why exchanges wait
for 6 confirmations. In Raft, a committed entry never goes back; here, "confirmed" is a degree, not a
state.

```mermaid
flowchart TD
    b101["block 101<br/>common ancestor"] --> a102["A: 102 (contains TX2)"]
    a102 --> a103["A: 103"]
    a103 --> a104["A: 104<br/>chainwork 210"]
    b101 --> b102["B: 102"]
    b102 --> b103["B: 103"]
    b103 --> b104["B: 104"]
    b104 --> b105["B: 105<br/>chainwork 212, wins"]
    a104 -. "reconnect: ActivateBestChainStep<br/>DisconnectTip x2, then ConnectTip x3" .-> b105
    a102 -. "TX2 goes back to the mempool,<br/>0 confirmations" .-> mpool["A's mempool"]
```

### Compact block relay (BIP 152)

A fork happens whenever two miners find blocks before each one has heard of the other's. So the
**propagation delay** directly sets the rate of stale blocks, and propagation is optimized hard.
Most of a block's transactions are already in each peer's mempool. So a node sends a
`CBlockHeaderAndShortTxIDs` (`blockencodings.h:90`): the header, a random nonce, a **6-byte short
ID** per transaction (`SHORTTXIDS_LENGTH = 6`, `:103`) and a few "prefilled" transactions (at least
the coinbase). The short ID is a SipHash of the wtxid, keyed from the header and the nonce
(`GetShortID`, `blockencodings.cpp:47`). The keying stops an attacker from mining collisions in
advance.

`NewPoWValidBlock` (`net_processing.cpp:2232`) builds the compact block and pushes it to peers that
asked for high-bandwidth mode (`m_requested_hb_cmpctblocks`). The name says the block has valid PoW.
My inference is that this happens before the block is fully connected, which saves a full
validation time on each hop. A node picks up to three high-bandwidth peers (`SENDCMPCT` with
`high_bandwidth=true`, `:1410`; the `size() >= 3` check at `:1399`). The receiver rebuilds the block
from its mempool (`PartiallyDownloadedBlock::InitData`). If transactions are missing it sends
`getblocktxn` for them. A short-ID collision gives `READ_STATUS_FAILED` and a fallback to a full
block.

```mermaid
sequenceDiagram
    participant M as Miner's node
    participant P as Peer (high-bandwidth mode)
    Note over P: earlier: SENDCMPCT(high_bandwidth=true)
    M->>P: cmpctblock: header, nonce, 6-byte short IDs, coinbase
    Note over P: match short IDs against mempool wtxids
    alt all transactions found
        Note over P: block rebuilt, validate, relay on
    else some missing
        P->>M: getblocktxn: indexes of missing transactions
        M->>P: blocktxn: those transactions
    end
```

For block 974,446 I can compute the size from the wire format (I did not capture a real message):
80 (header) + 8 (nonce) + 3,337 × 6 (short IDs) + the 221-byte coinbase + a few length bytes ≈
**20.3 KB**, against **1,742,795 bytes** for the full block. That is 1.2%.

## 3. UTXOs and the chainstate

Bitcoin has no balances. Its state is the **set of unspent outputs**. An output (`CTxOut`) is an
amount plus a `scriptPubKey` (the lock). A transaction input names a previous output by
`COutPoint` (txid + index, `primitives/transaction.h:29`) and supplies an unlocking script or
witness. A transaction is valid if each input refers to an existing unspent output, each lock
accepts its key, and outputs ≤ inputs. The difference is the fee.

In memory and on disk, one UTXO is a `Coin` (`coins.h:45`):

```cpp
class Coin
{
public:
    //! unspent transaction output
    CTxOut out;
    //! whether containing transaction was a coinbase
    bool fCoinBase : 1;
    //! at which height this containing transaction was included in the active block chain
    uint32_t nHeight : 31;
```

The height is stored for the coinbase maturity rule and for relative timelocks (BIP 68).

The **chainstate** is a LevelDB database (`dbwrapper.cpp:7-9` include `leveldb/db.h`). Its key is
`'C'` + outpoint (`DB_COIN{'C'}`, `txdb.cpp:28`), and its value is the compressed coin. Values are
XORed with a random **obfuscation key** stored in the database (`dbwrapper.cpp:287`), so that
antivirus scanners don't flag byte patterns from transactions. LevelDB is a log-structured merge
tree; see [08-lsm-trees.md](08-lsm-trees.md). A UTXO lookup is a point read, and spending is a
delete, so this is a good workload for an LSM. In front of LevelDB sits a stack of
`CCoinsViewCache` layers (`-dbcache`). Each cache entry carries two flags (`coins.h:111-173`):
**DIRTY** (differs from the parent) and **FRESH** (the parent does not have it). A coin that is
created and spent between two flushes is FRESH, so the cache can drop it without ever writing to
disk. That is an important optimization, because many outputs are spent within a few blocks.

`ConnectBlock` (`validation.cpp:2368`) is the state transition function. In order:

| Step | Code | What fails |
|---|---|---|
| BIP30: no txid may overwrite an unspent coin | `:2540` | `bad-txns-BIP30` |
| each tx: inputs exist and are unspent, amounts in range | `Consensus::CheckTxInputs` `:2607` | `bad-txns-inputs-missingorspent` etc. |
| relative timelocks | `SequenceLocks` `:2629` | `bad-txns-nonfinal` |
| signature-operation budget | `:2641` | `bad-blk-sigops` |
| scripts, **in parallel** on a check queue | `CheckInputScripts(... &vChecks)` `:2655`, `CCheckQueueControl` `:2588` | `block-script-verify-flag-failed` |
| spend inputs, add outputs, record undo data | `UpdateCoins(tx, view, blockundo...)` `:2672` | |
| coinbase ≤ subsidy + fees | `GetBlockSubsidy` `:2682` | `bad-cb-amount` |
| write the undo file, move the best-block pointer | `WriteBlockUndo` `:2709`, `SetBestBlock` `:2726` | |

The **undo data** (`rev*.dat`) holds the coins each block spent. `DisconnectBlock` (`:2170`) uses it
to put them back during a reorg. Without it a node could not go back without replaying history.
`CheckBlock` (`:3999`) runs earlier and without context: the header's PoW, the Merkle root, the size
limits, "first tx is coinbase, no other is", and per-transaction sanity checks (including duplicate
inputs, CVE-2018-17144).

The subsidy halves every 210,000 blocks (`kernel/chainparams.cpp:114`) with a right shift:
`nSubsidy >>= halvings;` (`validation.cpp:1836`). That shift is the whole "21 million" rule.

**Experiment numbers** (regtest node A at height 106, after the reorg):

```
{"height":106,"txouts":108,"bogosize":7824,"disk_size":0,"total_amount":5300}
17K	.../regtest/chainstate
18M	.../regtest/blocks
```

There are 108 UTXOs worth 5,300 BTC: 106 coinbases × 50, minus nothing, because fees only move value
around. `disk_size` was 0 because the cache had not been flushed yet, which shows the cache layers at
work. After a clean stop the chainstate directory was 17 KB: a LevelDB `000003.log`, `CURRENT`,
`LOCK`, `MANIFEST`. The `blocks` directory is 18 MB because `blk00000.dat` is preallocated. I could
not measure the mainnet chainstate size without a sync.

## 4. Transactions: Script, SegWit, Taproot, and the mempool

### Script is a stack language without loops

`EvalScript` (`script/interpreter.cpp:417`) is a `switch` over opcodes on a stack of byte vectors.
It has no loops and no jumps backwards, so every script ends. Limits come from `script/script.h`: 520
bytes per pushed element (`:29`), 201 non-push opcodes (`:32`), 1000 stack items (`:44`).
`VerifyScript` (`:2012`) runs the spender's `scriptSig` first, then the output's `scriptPubKey` **on
the same stack**, and accepts if the top of the stack is true.

The classic lock is **P2PKH**, "pay to public key hash". I built one by hand for the genesis block's
key hash, then base58check-encoded it:

```
== P2PKH scriptPubKey 76a91462e907b15cbf27d5425399ebf6f0fb50ebb88f1888ac = OP_DUP OP_HASH160 <62e907b15cbf27d5..20B> OP_EQUALVERIFY OP_CHECKSIG (25 bytes)
   base58check address: 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
```

That is the well-known genesis address. Spending it means pushing `<sig> <pubkey>`:

```mermaid
flowchart TD
    s0["scriptSig runs: push sig, push pubKey<br/>stack: sig, pubKey"] --> s1["OP_DUP (case at :804)<br/>stack: sig, pubKey, pubKey"]
    s1 --> s2["OP_HASH160 (:1035) = RIPEMD160(SHA256(top))<br/>stack: sig, pubKey, hash"]
    s2 --> s3["push 20-byte hash from scriptPubKey<br/>stack: sig, pubKey, hash, expected"]
    s3 --> s4["OP_EQUALVERIFY (:898)<br/>fail now unless equal; stack: sig, pubKey"]
    s4 --> s5["OP_CHECKSIG (:1069)<br/>ECDSA verify over the sighash<br/>stack: true"]
```

I also parsed by hand the transaction in block 170, the first payment from Satoshi to Hal Finney
(the parser handles the varints, the outpoint, the script length, the sequence and the locktime):

```
== tx f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16  (275 bytes)
  version 1
  inputs 1
   in0: prevout 0437cd7f8525ceed2324359c2d0ba26006d92d856a9c20fa0241106ee5a597c9:0  scriptSig 72 bytes  seq ffffffff
        scriptSig = PUSH71 <DER sig ...768d1d0901> (last byte = sighash 0x1)
  outputs 2
   out0: 10.0 BTC  scriptPubKey (67 B) = <04ae1a62fe09c5f5..65B> OP_CHECKSIG
   out1: 40.0 BTC  scriptPubKey (67 B) = <0411db93e1dcdb8a..65B> OP_CHECKSIG
  locktime 0  consumed 275 of 275
```

This is even older than P2PKH. It is **P2PK**: the 65-byte uncompressed public key sits in the output
itself, and the input is just a signature. The signature's last byte, `0x01`, is `SIGHASH_ALL`: it
signs all inputs and outputs. Double-SHA256 of the 275 bytes gives the txid. The signatures here are
ECDSA over secp256k1; for how signatures work in general, see [40-tls13.md](40-tls13.md).

### SegWit (2017) and Taproot (2021)

The serialization comment at `primitives/transaction.h:184-199` shows the SegWit trick: an
"extended" format with a `0x00` marker and a flag byte, then the witness stacks after the outputs.
Old nodes never see this format. The **txid** leaves the witness out, and the **wtxid** includes it
(`primitives/transaction.cpp:83` vs `:92`). This fixed *transaction malleability*: a third party could
change a signature's encoding and thus the txid, which broke chains of unconfirmed transactions. Now
signatures are not part of the txid. The witnesses are committed in a second Merkle tree
(`BlockWitnessMerkleRoot`, `consensus/merkle.cpp:86`), whose root goes into an output of the
coinbase.

The block limit became **weight**: non-witness bytes count 4, witness bytes count 1, and the limit is
`MAX_BLOCK_WEIGHT{4'000'000}` (`consensus/consensus.h:15`).

A SegWit output is "version + program". `VerifyWitnessProgram` (`interpreter.cpp:1927`) shows that
**P2WPKH** is P2PKH rebuilt on the fly:

```cpp
        } else if (program.size() == WITNESS_V0_KEYHASH_SIZE) {
            // BIP141 P2WPKH: 20-byte witness v0 program (which encodes Hash160(pubkey))
            ...
            exec_script << OP_DUP << OP_HASH160 << program << OP_EQUALVERIFY << OP_CHECKSIG;
```

**Taproot** (witness v1, 32-byte program, `:1957`) locks to one tweaked public key. A *key-path*
spend is a single Schnorr signature (`checker.CheckSchnorrSignature`, `:1972`). A *script-path* spend
reveals one leaf script plus a Merkle path (the control block, `VerifyTaprootCommitment`, `:1913`),
proving that the key committed to that script tree. The other scripts stay hidden. On chain, a 2-of-3
multisig that is spent cooperatively looks the same as a single-key payment.

**Experiment.** The regtest wallet in v32.1 spent a P2WPKH coin to a Taproot (`bech32m`) address:

```json
{"size":246,"vsize":165,"weight":657,
 "vin":[{"txinwitness":[142,66],"scriptSig":""}],
 "vout":[{"value":48.4999835,"type":"witness_v1_taproot","asm":"1 adfa7e19..."},
         {"value":1.5,"type":"witness_v1_taproot","asm":"1 b74107fe..."}]}
```

The witness is 71 bytes of DER signature and 33 bytes of compressed public key (142 and 66 hex
characters), and the `scriptSig` is empty. 246 bytes on the wire, but weight 657 → **vsize 165**, so
the witness gets the 75% discount. The change output is Taproot as well.

### The mempool: policy, not consensus

The mempool holds valid, unconfirmed transactions. Its rules are **policy** (`src/policy/`), and each
node may choose its own: a transaction that breaks policy but not consensus is still valid in a
block. Defaults in this source: minimum relay fee `DEFAULT_MIN_RELAY_TX_FEE{100}` sat/kvB = 0.1
sat/vB (`policy/policy.h:70`); `MAX_STANDARD_TX_WEIGHT{400'000}` (`:38`); a 300 MB pool
(`kernel/mempool_options.h:19`); expiry after 336 h = 2 weeks (`:23`).

The big recent change is **cluster mempool**. The comment at `txmempool.h:143-155` says a `TxGraph`
"partition[s] the mempool into connected clusters" and handles "sorting the mempool optimally for
block inclusion, taking into account dependencies". `DEFAULT_CLUSTER_LIMIT{64}` transactions and
`DEFAULT_CLUSTER_SIZE_LIMIT_KVB{101}` are the new limits (`policy.h:72-74`). Each cluster is
*linearized* into chunks with decreasing fee rate. The miner takes the best chunks and eviction drops
the worst. This replaces the old ancestor/descendant score heuristics. In regtest the mempool entry
shows the new `chunk` fee field:

```
mempool on a: {"size":1,"bytes":165,"usage":1224,"mempoolminfee":1e-06,"minrelaytxfee":1e-06}
mempool entry: {"vsize":165,"weight":657,"fees":{"base":1.65e-05,...,"chunk":1.65e-05},"ancestorcount":1}
```

The fee is 1,650 sat for 165 vB = **10 sat/vB**, the `-fallbackfee=0.0001` BTC/kvB I set.
`minrelaytxfee` 1e-06 BTC/kvB is the 100 sat/kvB default. The 165-byte transaction uses 1,224 bytes
of mempool memory (`usage`). The peer's mempool was still empty 2 s later: Bitcoin Core delays and
batches tx announcements on purpose (a privacy measure; I did not read that code here).

## 5. Ethereum: accounts, the EVM, and gas

An Ethereum account is four fields (`core/types/state_account.go:31`):

```go
type StateAccount struct {
	Nonce    uint64
	Balance  *uint256.Int
	Root     common.Hash // merkle root of the storage trie
	CodeHash []byte
}
```

An account with code is a **contract**. Its storage is a separate map of 32-byte keys to 32-byte
values with its own trie root. A transaction is `(nonce, to, value, data, gas limit, fee fields,
signature)`. The **nonce** gives replay protection and ordering: each account's transactions run in
nonce order. Bitcoin needs no nonce for this, because a UTXO can be spent only once. Five
transaction types exist (`core/types/transaction.go:50-54`): legacy `0x00`, access list `0x01`,
EIP-1559 dynamic fee `0x02`, blob `0x03`, and EIP-7702 set-code `0x04`.

### The EVM: a stack machine with 256-bit words

The stack holds `uint256.Int` (`core/vm/stack.go:28`), up to `StackLimit = 1024` items
(`params/protocol_params.go:84`). Call depth is also limited to 1024 (`:80`). 256-bit words fit
Keccak-256 hashes and secp256k1 field elements in one slot. `opAdd` (`instructions.go:29`) is just
`x, y := scope.Stack.pop1Peek1(); y.Add(x, y)`. Memory is a byte array that grows on demand, and the
cost of growth is quadratic: 3 gas per word plus words²/512 (`gas_table.go`, `memoryGasCost`).

`EVM.Run` (`interpreter.go:96`) picks one of two loops. With a tracer, or with extra EIPs or
Verkle rules, it uses the hand-written `execTraced`. Otherwise it uses `execUntraced`, which is
**generated** (`interpreter_gen.go`, "Hot, fork-stable opcodes get their own case, with static gas
and stack bounds emitted as constants"). This is new in this source. The table loop shows the
metering most clearly (`interpreter.go:189-250`):

```mermaid
flowchart TD
    fetch["op = contract.GetOp(pc)<br/>operation = jumpTable[op]"] --> stk{"minStack <= stack.len() <= maxStack?"}
    stk -- no --> err1["ErrStackUnderflow / Overflow"]
    stk -- yes --> cg{"charge operation.constantGas"}
    cg -- "not enough" --> oog["ErrOutOfGas: whole call reverts,<br/>gas is still paid"]
    cg -- ok --> dyn["meterDynamicGas:<br/>memorySize, then dynamicGas()<br/>(cold/warm access, memory growth, state gas)"]
    dyn --> mem["mem.Resize(memorySize)"]
    mem --> ex["operation.execute(&pc, evm, scope)"]
    ex -- "STOP / RETURN / REVERT / error" --> done["return"]
    ex --> inc["pc++"] --> fetch
```

Gas does two jobs. It **bounds work**, which the halting problem makes necessary once the language
has loops: every transaction states a gas limit, and running out reverts the call. And it **prices
state**: storage costs far more than arithmetic, because every node must keep that slot forever.

Since EIP-2929 (Berlin), the first touch of a storage slot in a transaction is **cold** and later
touches are **warm** (`operations_acl.go:101`, `gasSLoadEIP2929`):

```go
	if _, slotPresent := evm.StateDB.SlotInAccessList(contract.Address(), slot); !slotPresent {
		evm.StateDB.AddSlotToAccessList(contract.Address(), slot)
		return GasCosts{ExecutionGas: params.ColdSloadCostEIP2929}, nil
	}
	return GasCosts{ExecutionGas: params.WarmStorageReadCostEIP2929}, nil
```

The constants are `ColdSloadCostEIP2929 = 2100` and `WarmStorageReadCostEIP2929 = 100`
(`protocol_params.go:68-69`). SSTORE (`makeGasSStoreFunc`, `operations_acl.go:29`) follows EIP-2200's
cases: no-op = warm read; zero → nonzero = 20,000; nonzero → other = 5,000 − 2,100 = 2,900; plus
refunds for clearing a slot.

### Experiment: a hand-written contract, traced per opcode

I wrote 27 bytes of runtime bytecode by hand, with a 12-byte constructor that copies it and returns it:

```
runtime 27 bytes: 600054600101600055600054600052602a60206000a16001545000
  PUSH1 0 SLOAD  PUSH1 1 ADD  PUSH1 0 SSTORE     ; slot0 = slot0 + 1
  PUSH1 0 SLOAD  PUSH1 0 MSTORE                  ; read it again (warm), put it in memory
  PUSH1 0x2a PUSH1 32 PUSH1 0 LOG1               ; emit a log, topic 0x2a, data = new value
  PUSH1 1 SLOAD POP STOP                         ; read a different slot (cold)
```

I deployed it on geth `--dev` and called it three times. `debug_traceTransaction` returned the gas
per opcode. I ran it against **two rule sets**:

- **Osaka**, which is what mainnet runs: `params/chainspecs/mainnet.json` has `osakaTime` 1764798551
  (2025-12-03) and `amsterdamTime: null`. I got this by `geth init` with the dev genesis minus its
  next fork, then `geth --dev --datadir`.
- Plain `geth --dev`. Its config (`params/config.go:101`) enables a fork called **Bogota** at 0, whose
  jump table is the Amsterdam table (`newBogotaInstructionSet` → `newAmsterdamInstructionSet`,
  `jump_table.go:95-112`), with EIP-8037 (state gas) and EIP-8038 (state-access repricing). These
  rules are not on mainnet yet.

| opcode (call 1: slot 0 → 1) | Osaka gasCost | Bogota/Amsterdam gasCost | why |
|---|---|---|---|
| `SLOAD` slot 0, first touch | 2100 | 2100 | cold |
| `SSTORE` 0 → 1 | **20000** | **10100** + 97,920 state gas | Osaka: create slot. 8038: 100 warm + 10,000 write. 8037: 64 bytes × 1530/byte |
| `SLOAD` slot 0 again | 100 | 100 | warm |
| `MSTORE` (first memory word) | 6 | 6 | 3 + 3 memory expansion |
| `LOG1`, 32 bytes data | 1006 | 1006 | 375 + 375 per topic + 8 × 32 |
| `SLOAD` slot 1 | 2100 | 2100 | cold |
| **tx gasUsed, call 1** | **46,344** | **134,364** | |
| `SSTORE` 1 → 2 (calls 2, 3) | **2900** | **10100** | Osaka: 5000 − 2100. 8038: warm + write |
| **tx gasUsed, calls 2 and 3** | **29,244** | **36,444** | |

The totals add up exactly. 21,000 intrinsic + 25,344 for the opcodes = 46,344 (Osaka call 1). For
Bogota: 46,344 − 20,000 + 10,100 + 97,920 = 134,364. Two details only show up when running it:

1. Under Bogota, the trace's `gasCost` for SSTORE says 10,100, but `gasLeft` fell from 276,888 to
   168,868, which is 108,020. The extra **97,920 is "state gas"**, a separate dimension in
   EIP-8037. `gasSStore8037And8038` (`gas_table.go:680`) returns `GasCosts{ExecutionGas: access +
   params.StorageWriteAmsterdam, StateGas: stateSet}` with `stateSet = params.StorageCreationSize *
   evm.Context.CostPerStateByte` = 64 × 1530. The tracer's `gasCost` shows only execution gas.
2. My first run used a 100,000 gas limit. Under Bogota all three calls **ran out of gas at SSTORE**:
   79,000 left could not cover 108,020. The receipts had `status 0x0` and `gasUsed 100000`: the work
   was reverted, but all of the gas was charged. The same transaction would have succeeded on
   mainnet with 54k gas to spare. So gas limits that worked before can fail after a repricing.

The other numbers: deploying the 39-byte init code cost 58,956 gas (it was the same under both rule
sets). `eth_getCode` returned exactly my 27 runtime bytes. A cold storage read (2,100) costs 700× an
`ADD` (3), and creating a slot cost 6,667× an `ADD` on Osaka. These ratios say what the network finds
expensive: disk-backed state, not computation.

## 6. State as a Merkle Patricia trie; receipts, logs and blooms

Bitcoin's header commits only to the transactions. Ethereum's header commits to the **whole state**
(`stateRoot`), plus `transactionsRoot` and `receiptsRoot`. All three are roots of a **Merkle
Patricia trie** (MPT): a radix-16 trie over the nibbles of the key, in which each node is RLP-encoded
and referenced by its Keccak-256 hash. A node can prove "account X has balance Y" to someone who
holds only the header. The cost is that every state write rehashes a path from leaf to root.

geth's node types (`trie/node.go:39`):

| type | content | role |
|---|---|---|
| `fullNode` | `Children [17]node` | branch: 16 nibble children + a value slot |
| `shortNode` | `Key []byte; Val node` | an extension (Val is a node) or a leaf (Val is a value), with a hex-prefix encoded path |
| `hashNode` | 32 bytes | a child that is on disk, not loaded yet |
| `valueNode` | bytes | the stored value |

`Trie.insert` (`trie/trie.go:405`) is the whole algorithm. At a `shortNode` it computes the common
prefix length. If the whole key matches it recurses. Otherwise it creates a `fullNode` at the point
where they differ, puts both remainders under it, and keeps a shorter `shortNode` above if the
common prefix is not empty. At a `fullNode` it recurses into child `key[0]`. At `nil` it creates a
leaf. At a `hashNode` it loads the node from the database first. The hasher has one more rule
(`trie/hasher.go:68`): `if len(enc) < 32` the node is **embedded** in its parent instead of hashed.
Small nodes do not get their own database entry.

The account trie is a "secure" trie (`trie/secure_trie.go`): keys are `keccak(address)`, not the
address. This keeps the trie balanced, because an attacker cannot choose where their keys land.

### Experiment: a 60-line MPT in Python, checked against geth

I wrote insert + root following `trie.go` and `hasher.go`: hex-prefix encoding, RLP, the <32-byte
embedding rule. Then I checked it against the known roots in geth's `trie/trie_test.go:172-192`
(`TestInsert`) and the empty root in `core/types/hashes.go:26`:

```
empty root        56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421
doe/dog/dogglesworth 8aad789dff2f538bca5d8ea56e8abe10f4c7ba3a5dea95fea4cd6e7c3a1168d3
one key A         d23786fb4a010da3ce639d66d5e904a11dbc02746d1ce25029e53290cabf28ab
```

All three match. The empty root is `keccak(rlp(""))` = `keccak(0x80)`. It also appeared as the
`withdrawalsRoot` of every dev block, since dev blocks have no withdrawals. The shape of the
3-key trie:

```
ext path=646f6   enc 38 B
  branch value=None  enc 61 B
    [5]
      leaf path= value=b'reindeer'  enc 11 B
    [7]
      branch value=b'puppy'  enc 37 B
        [6]
          leaf path=76c6573776f727468 value=b'cat'  enc 15 B
```

```mermaid
flowchart TD
    root["extension, path 6 4 6 f 6<br/>('do' + first nibble of the 3rd byte)<br/>38 B, hashed: this hash is the root"] --> b1["branch, 61 B, hashed"]
    b1 -- "nibble 5 ('e' = 0x65)" --> l1["leaf, empty path, 'reindeer'<br/>11 B, under 32 so embedded in the branch"]
    b1 -- "nibble 7 ('g' = 0x67)" --> b2["branch with value 'puppy' (key 'dog' ends here)<br/>37 B, hashed"]
    b2 -- "nibble 6" --> l2["leaf, path 7 6c 65 73 77 6f 72 74 68<br/>(rest of 'g', then 'lesworth')<br/>value 'cat', 15 B, embedded"]
```

A stronger test: in each geth dev block I rebuilt `transactionsRoot` and `receiptsRoot` with my own
code. The key is `rlp(index)` and the value is the raw transaction (`eth_getRawTransactionByHash`)
or the raw receipt (`debug_getRawReceipts`):

```
block 2: 1 receipts. our receiptsRoot 67d660512df0bb76e208c6402ab5dd029be71bc30a1535d301132e35e41ee2bf
                     header receiptsRoot 0x67d660512df0bb76e208c6402ab5dd029be71bc30a1535d301132e35e41ee2bf
                  our transactionsRoot 272128d10b587ffb25db0e27464d029dd993784554a9563f57051bbd702a501f
               header transactionsRoot 0x272128d10b587ffb25db0e27464d029dd993784554a9563f57051bbd702a501f
```

They matched in all three runs (Osaka, Bogota, and the failing 100k-gas run).

### Where the state lives, and where it is going

In memory, `StateDB` (`core/state/statedb.go`) caches `stateObjects` per address. It keeps a
**journal** of every change, so that `Snapshot()` / `RevertToSnapshot()` (`:762-767`) can undo a
failed inner call. This is how one `CALL` can revert while the outer call goes on. It also keeps the
access list (warm/cold) and transient storage. `IntermediateRoot` (`:929`) rehashes the dirty tries.
On disk, geth stores the trie nodes in a key-value store. The dev node's log said `Using pebble as the
backing database`, and `go.mod` pulls in `cockroachdb/pebble/v2`. Pebble is an LSM tree in Go based
on RocksDB's design ([08-lsm-trees.md](08-lsm-trees.md)). My dev chaindata directory, after 4 blocks,
was 14 MB of Pebble files (`000015.sst`, `MANIFEST-*`, WAL `.log` files) plus an `ancient/` freezer.

The MPT has two problems: proofs are big (a branch node on the path
carries up to 15 sibling hashes, 32 bytes each) and Keccak hashing is slow. This source shows the next step in progress. `trie/bintrie/` implements a
**binary** trie per **EIP-7864** (the `ChunkedCode` comment says "according to EIP-7864
specification"), hashed with **SHA-256** (`trie/bintrie/hasher.go:20`, `crypto/sha256`).
`trie/transitiontrie/transition.go:31` describes "a single interface to the old MPT trie and the new
verkle/binary trie", and the binary has an `--override.ubt` ("unified binary tree") flag. The earlier
**Verkle** plan (EIP-4762 gas rules) is still visible: `operations_verkle.go`,
`chargeVerkleCodeChunkGas`, and Verkle-named constants in `bintrie/key_encoding.go`. My reading of
the names and comments is that geth moved from Verkle to a binary tree with the same key layout. I
did not read the EIPs to confirm this.

### Receipts, logs and the bloom filter

Each transaction produces a receipt (`core/types/receipt.go:53`). Its consensus fields are `Type`,
`PostState`/`Status`, `CumulativeGasUsed`, `Bloom`, `Logs`. A log is (address, up to 4 topics, data).
That is how contracts emit events for off-chain readers; logs are not readable by contracts. To find
"all Transfer events of token X" without reading every receipt, each receipt and each header carries
a **2048-bit bloom filter** (`bloom9.go:35`, `BloomByteLength = 256`). Each address and topic sets 3
bits, taken from the low 11 bits of three 2-byte pairs of its Keccak hash (`bloomValues`, `:143`):

```go
	v1 := byte(1 << (hashbuf[1] & 0x7))
	...
	i1 := BloomByteLength - uint((binary.BigEndian.Uint16(hashbuf[0:])&0x7ff)>>3) - 1
```

The receipt of my call 1 (Osaka run):

```
logsBloom: 256 bytes, 6 bits set: [149, 164, 260, 639, 1404, 1742]
bits for address [164, 639, 1404]  bits for topic 0x..2a [149, 260, 1742]
```

One log: the contract's address and one topic, 3 bits each = 6 bits, and my Python recomputation of
which bits matches geth's. The failed 100k-gas call had a receipt with `logs: []` and **0 bits set**:
a reverted call leaves no logs. Same bloom idea as the SSTable blooms in
[08-lsm-trees.md](08-lsm-trees.md), but here the bloom is part of consensus. In a full block it
saturates, so it helps little on mainnet today. My inference: that is why log indexing now happens in
separate indexes outside consensus.

## 7. Proof of stake: slots, epochs, LMD-GHOST, Casper FFG, and two clients

Since the Merge, the execution client does not decide which block is canonical. geth's
`consensus/beacon` engine shows what is left of PoW in the header: `beaconDifficulty = common.Big0`
and `beaconNonce = types.EncodeNonce(0)` (`consensus/beacon/consensus.go:35-36`). `verifyHeader`
(`:208`) rejects any header with a non-zero nonce, uncles, or a difficulty other than 0. The dev
blocks showed exactly that: `difficulty 0x0`, `nonce 0x0000000000000000`. The `mixHash` field now
holds the beacon chain's RANDAO randomness (EIP-4399; from the EIP, not code I read).

The **consensus client** (Prysm, Lighthouse, Teku, Nimbus, Lodestar, Grandine; none of these are in
the repos I read) runs the beacon chain and drives geth through the **Engine API**
(`eth/catalyst/api.go`): `NewPayloadV1..` (`:789`) says "execute and validate this block",
`ForkchoiceUpdatedV1..V4` (`:171-223`) says "this is the head, this block is safe, this one is
final" (`SetFinalized`, `SetSafe` at `:371`, `:385`), and `GetPayload` asks geth to build a block.
`geth --dev` drives itself through the same API with a **simulated beacon**
(`eth/catalyst/simulated_beacon.go`). Peer-to-peer is split the same way. geth's devp2p `eth`
protocol (versions 69-72, `eth/protocols/eth/protocol.go:33-45`) and `snap` carry transactions,
headers, bodies and receipts. Blocks and attestations are gossiped by the consensus client on its own
libp2p network (from the specs, not code I read).

Time is split into **slots** of `SLOT_DURATION_MS = 12000` (`configs/mainnet.yaml:74`) and **epochs**
of `SLOTS_PER_EPOCH = 32` slots = 6.4 minutes (`phase0/beacon-chain.md:618`). In each slot one
validator, chosen pseudo-randomly from RANDAO, proposes a block. Every validator **attests** once per
epoch. An attestation contains two votes:

- an **LMD-GHOST vote** for the head block it sees, used for the fork choice;
- an **FFG vote** "source → target", where the source is the last justified checkpoint and the target
  is the first block of the current epoch (the checkpoint).

**LMD-GHOST** (Latest Message Driven, Greedy Heaviest Observed SubTree) is `get_head`
(`phase0/fork-choice.md:485`):

```python
    head = ForkChoiceNode(root=store.justified_checkpoint.root)
    while True:
        children = [child for child in get_node_children(store, head) if child in nodes]
        if len(children) == 0:
            return head
        # Sort by latest attesting balance with ties broken lexicographically
        head = max(children, key=lambda child: (get_weight(store, child), child.root))
```

Start at the justified checkpoint. At each fork, step into the child whose **subtree** has the most
stake among the validators' *latest* votes. Bitcoin compares whole chains by total work. GHOST
compares subtrees, so votes for a sibling block still count for their common parent. A validator's
older votes are replaced by its newest one ("latest message").

**Casper FFG** adds finality on top. In `weigh_justification_and_finalization`
(`phase0/beacon-chain.md:1963`), a checkpoint becomes **justified** when the target votes carry ≥ 2/3
of the active stake:

```python
    if current_epoch_target_balance * 3 >= total_active_balance * 2:
        state.current_justified_checkpoint = Checkpoint(
            epoch=current_epoch, root=get_block_root(state, current_epoch)
        )
```

A justified checkpoint becomes **finalized** when the next checkpoint is justified with it as the
source. That is the last rule: `if all(bits[0:2]) and old_current_justified_checkpoint.epoch + 1 ==
current_epoch`. Normally, then, a block is final about 2 epochs (≈ 12.8 min) after it is proposed.
To revert a finalized block, two conflicting checkpoints would both need 2/3 of the stake, so at
least 1/3 of the stake must have voted twice. That is provable from the signed votes, and those
validators get **slashed**. This is the same quorum-intersection argument as in BFT and Raft
([16-raft-etcd.md](16-raft-etcd.md)), with stake instead of node count. It is also the core
difference from Bitcoin, where no amount of waiting gives a hard guarantee.

```mermaid
stateDiagram-v2
    [*] --> Proposed: slot n, proposer publishes block
    Proposed --> Head: LMD-GHOST picks the heaviest subtree<br/>from latest attestations
    Head --> Orphaned: a sibling subtree gets more attesting stake
    Head --> Justified: its epoch checkpoint gets 2/3 of stake as FFG target
    Justified --> Finalized: next checkpoint justified with this one as source
    Finalized --> [*]: reverting needs 1/3 of stake slashed
```

The table below puts the three systems from these notes side by side:

| | Raft ([16](16-raft-etcd.md)) | Bitcoin (Nakamoto) | Ethereum (Gasper) |
|---|---|---|---|
| Who votes | fixed member list | anyone with hash power | validators weighted by stake |
| Sybil resistance | membership is configured | cost of electricity and hardware | cost of locked capital |
| Leader | elected per term | whoever finds a block first | assigned per slot by RANDAO |
| Fork choice | none needed (one leader per term) | most cumulative work | LMD-GHOST from the justified checkpoint |
| Finality | on majority commit | never absolute, ~6 blocks by convention | Casper FFG, ~2 epochs |
| Under a network partition | minority side stops (safety over liveness) | both sides keep going, one side is reorged out later | both sides keep proposing; neither finalizes without 2/3 (inactivity leak, not read here) |

## Things that make Bitcoin and Ethereum special

- **Consensus without a member list.** Bitcoin replaces "a majority of known nodes" with "the chain
  with the most work". Retargeting keeps blocks at about 10 minutes whatever the hash rate. I
  reproduced the latest retarget bit for bit: 13.27 days → difficulty ×1.0554.
- **Memoryless mining.** The attempts are geometric (66 to 4,920 for the same 4,096 expected).
  That randomness is why forks happen, and why compact blocks (~20 KB instead of 1.7 MB) matter.
- **Reorgs are the normal path.** `ActivateBestChainStep` disconnects and connects blocks using undo
  data. In regtest a 2-confirmation transaction dropped to 0 and went back into the mempool.
- **The state is a set of coins (Bitcoin) or a hashed map (Ethereum).** The UTXO set lives in LevelDB
  behind DIRTY/FRESH caches. Ethereum's whole state sits under one 32-byte `stateRoot` in a Merkle
  Patricia trie in Pebble; I matched geth's roots with my 60-line Python trie.
- **Programs with a price list.** Script has no loops and is a predicate. The EVM is general, and gas
  prices each opcode by what it costs the network: an `ADD` costs 3, a cold `SLOAD` 2,100, a new slot
  20,000. A repricing that is already coded (EIP-8037/8038) raises the cost of a new slot to 108,020.
- **Malleability-proof IDs.** SegWit takes signatures out of the txid. The witness discount gave the
  measured P2WPKH spend a vsize of 165 for 246 bytes.
- **Two-layer consensus in Ethereum.** A GHOST fork choice gives a head every 12 s, and FFG makes it
  final after ~2 epochs with a 1/3-slashable guarantee. The node is two programs joined by the Engine
  API.

## Where to start reading

1. Bitcoin, structure: `src/primitives/block.h` (the header, `:26`), `src/primitives/transaction.h`
   (`COutPoint` `:29`, `CTxIn` `:62`, `CTxOut` `:140`, serialization comment `:184`),
   `src/consensus/merkle.cpp` (the CVE-2012-2459 comment and `ComputeMerkleRoot` `:51`).
2. Bitcoin, consensus: `src/pow.cpp` (all 171 lines), `src/chain.cpp` `GetBitsProof` (`:120`),
   `src/node/blockstorage.cpp` `CBlockIndexWorkComparator` (`:174`), then `src/validation.cpp`:
   `CheckBlock` (`:3999`), `ConnectBlock` (`:2368`), `ActivateBestChainStep` (`:3272`),
   `DisconnectBlock` (`:2170`).
3. Bitcoin, state and scripts: `src/coins.h` (`Coin` `:45`, the DIRTY/FRESH comment `:105`),
   `src/txdb.cpp`, `src/script/interpreter.cpp` (`EvalScript` `:417`, `VerifyWitnessProgram` `:1927`,
   `VerifyScript` `:2012`).
4. Bitcoin, network and policy: `src/blockencodings.h`, `src/net_processing.cpp` (`NewPoWValidBlock`
   `:2232`), `src/txmempool.h` (TxGraph comment `:143`), `src/policy/policy.h`.
5. geth, EVM: `core/vm/jump_table.go` (the `operation` struct `:36`, the fork tables),
   `core/vm/interpreter.go` (`Run` `:96`, the loop `:189`), `core/vm/operations_acl.go`,
   `core/vm/gas_table.go`, `params/protocol_params.go`.
6. geth, state: `trie/node.go`, `trie/trie.go` (`insert` `:405`), `trie/hasher.go`,
   `trie/encoding.go`, `core/state/statedb.go`, then `trie/bintrie/` for the future.
7. geth, consensus split: `consensus/beacon/consensus.go`, `eth/catalyst/api.go`,
   `eth/catalyst/simulated_beacon.go`. Then the specs: `consensus-specs/specs/phase0/fork-choice.md`
   (`get_head`) and `beacon-chain.md` (`weigh_justification_and_finalization`).
8. Try it:
   ```bash
   # Bitcoin: two regtest nodes and a reorg (release tarball from bitcoincore.org/bin/)
   bitcoind -regtest -daemonwait -datadir=/tmp/a -port=18444 -rpcport=18443
   bitcoin-cli -regtest -datadir=/tmp/a createwallet w
   bitcoin-cli -regtest -datadir=/tmp/a generatetoaddress 101 $(bitcoin-cli -regtest -datadir=/tmp/a getnewaddress)
   bitcoin-cli -regtest -datadir=/tmp/a getchaintips
   # check a real header's PoW
   curl -s https://mempool.space/api/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f/header
   # Ethereum: dev node, then trace a call per opcode
   geth --dev --http --http.api eth,debug
   curl -s -X POST -H 'content-type: application/json' localhost:8545 \
     --data '{"jsonrpc":"2.0","id":1,"method":"debug_traceTransaction","params":["<txhash>",{}]}'
   ```

---

[← 45. Dynamo, Cassandra, ScyllaDB](45-dynamo-cassandra-scylla.md) · [Index](README.md) · [47. Build caching →](47-bazel-nx.md)
