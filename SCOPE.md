# Filecoin Immunefi Scope Manifest

Scope checked against:

- https://immunefi.com/bug-bounty/filecoin/scope/
- https://immunefi.com/bug-bounty/filecoin/resources/

Current in-scope assets represented here:

## Proofs Stack

- Filecoin Proofs FFI: `proofs/rust-fil-proofs-ffi`
- Filecoin Proofs API: `proofs/rust-filecoin-proofs-api`
- Filecoin Proofs in Rust: `proofs/rust-fil-proofs`
- zk-SNARK library: `proofs/bellperson`
- Merkle tree library: `proofs/merkletree`
- Rust Poseidon implementation: `proofs/neptune`
- Futhark neptune-compatible Poseidon: `proofs/neptune-triton`
- Pairing-friendly curves crate: `proofs/paired`

## Node, Miner, Actors, and FVM

- Lotus reference node: `integrations/lotus`
- Lotus miner node: `integrations/lotus/miner`
- Boost: `integrations/boost`
- Built-in actors: `integrations/builtin-actors`
- FVM reference implementation: `integrations/ref-fvm`
- Fast Finality for Filecoin: `integrations/go-f3`

## Supporting Protocol Libraries

- CBOR generator: `support/cbor-gen`
- Graphsync: `support/go-graphsync`
- Filecoin address type: `support/go-address`
- AMT IPLD: `support/go-amt-ipld`
- Bitfield: `support/go-bitfield`
- CBOR utilities: `support/go-cbor-util`
- Crypto utilities: `support/go-crypto`
- Data transfer: `support/go-data-transfer`
- Commitment CID conversion utilities: `support/go-fil-commcid`
- Bit-padded byte stream tools: `support/go-padreader`
- Sector builder abstraction: `support/go-sectorbuilder`
- State machine: `support/go-statemachine`
- State store: `support/go-statestore`
- HAMT IPLD: `support/go-hamt-ipld`
- CBOR encoded merkledag: `support/go-ipld-cbor`

## Notes

- There are 29 Immunefi assets in scope, represented by 28 unique Git repositories here because `lotus/miner` is a scoped path inside the `lotus` repository.
- Re-check Immunefi before using this manifest for bounty work; program scope can change.
