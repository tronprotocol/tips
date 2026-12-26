```
tip: <to be assigned>
title: Post Quantum Cross Chain Bridge Shield
author: Paul O'Neil, founder of Quantova (@quantova-inc)
discussions-to: https://github.com/tronprotocol/tips/issues/959
status: Draft
type: Standards Track
category: Interface
created: 2026-12-19
requires: 899
```

## Simple Summary

A contract standard for a committee that approves cross chain message batch roots on the TRON Virtual Machine with post quantum signatures. A root becomes usable only once a strict majority of a named committee has signed it and a minimum settling age has passed. The committee signs with SLH-DSA-SHA2-128s, a stateless hash based scheme, and the contract verifies each signature through the TIP-899 TVM precompile.

## Abstract

This proposal describes a TVM contract, the bridge shield, that gates cross chain roots behind a quorum of post quantum attestations. It defines the committee model, the digests a signer binds to, the on chain verification path through the SLH-DSA precompile introduced by TIP-899, the minimum root age, revocation, committee rotation and the Merkle inclusion check a consumer uses to prove a message. It is the TRON member of the Quantum Bridge Shield family that Quantova authored as ERC-8443 and merged into the Ethereum ERC repository, and it speaks the same domain tags so a TRON deployment and an Ethereum one agree on the model.

## Motivation

A cross chain bridge decides which messages from another chain are real. Today that decision rests on a committee signing with ECDSA or BLS, both broken by a quantum computer. A bridge is a long lived store of value and a standing target, so the attestation that guards it must rest on an assumption that survives a quantum adversary.

TIP-899 brings post quantum signatures to TRON at the account, block and relay layers and adds TVM precompiles that verify them. A bridge is the natural first application of those precompiles, because the bridge committee is a small set of known signers whose job is exactly to attest. This proposal defines that application as a standard so that bridges, light clients and message layers on TRON share one audited model rather than each inventing its own.

The hash based choice matters. A committee needs high availability and long life. A stateful hash scheme such as LMS requires every signer to track which one time key has been used and to never reuse one, which a restored backup, a hot standby or a cloned node can break, and a stateful tree also signs only a fixed number of times before the key is spent. SLH-DSA is stateless. A signer is a key, there is no state to lose, redundant signers are safe and there is no key exhaustion to plan around. The cost is a larger signature, which is acceptable for a root that is approved rarely.

## Specification

### Committee and quorum

A guard holds a committee of `n` signers and a threshold `t`. The threshold is a strict majority, `t * 2 > n`, and `0 < t <= n`. A signer is a record of an SLH-DSA-SHA2-128s public key, 32 bytes, and an optional secp256k1 address used in hybrid mode. Public keys in a committee are distinct.

An action succeeds when `t` distinct signers produce a valid attestation over the action digest. Attestations are submitted in ascending signer order so no signer is counted twice.

### Domain binding and digests

Every signed digest binds the action to this chain, this guard, a fixed domain and the current epoch, so a signature can never be replayed across chains, guards, domains or epochs. The domain is an immutable 32 byte value chosen at deployment. The epoch increments on every committee change.

```
ROOT_TAG   = keccak256("ERC8443_ROOT_V1")
REVOKE_TAG = keccak256("ERC8443_REVOKE_V1")
CONFIG_TAG = keccak256("ERC8443_CONFIG_V1")

rootDigest(root)   = keccak256(abi.encode(ROOT_TAG,   chainid, guard, domain, epoch, root))
revokeDigest(root) = keccak256(abi.encode(REVOKE_TAG, chainid, guard, domain, epoch, root))
configDigest(c)    = keccak256(abi.encode(CONFIG_TAG, chainid, guard, domain, epoch,
                                          keccak256(abi.encode(c.signers)), c.threshold, c.mode))
```

`guard` is the contract address, `chainid` is the TRON chain id, `root` is the 32 byte Merkle batch root.

### Attestation and verification

A signer signs the 32 byte action digest with SLH-DSA-SHA2-128s in pure mode with an empty context. The signature is 7856 bytes. The guard verifies each attestation by calling the TIP-899 precompile `VerifySlhDsaSha2128s` at address `0x0200001b` with the input

```
input = digest (32 bytes) || signature (7856 bytes) || publicKey (32 bytes)   // 7920 bytes
```

and treats the attestation as valid when the call returns a 32 byte word equal to one. The public key comes from the committee record held on chain, so calldata carries only the signatures. Any other return value, including the empty return of an address with no code, counts as invalid. The guard therefore fails closed. If the precompile is not active the guard cannot approve anything, and it can never approve on a result it did not read as a one word.

A guard offers two modes. In post quantum mode an attestation is one SLH-DSA signature. In hybrid mode an attestation also carries a low s secp256k1 signature over the same digest, recovered to the signer address, which keeps a classical check during migration.

### Minimum root age and revocation

An approved root is usable only after a minimum settling age, with a floor of sixty seconds, so a watcher has a window to revoke a wrong root before anything acts on it. `isApproved(root)` is true when the root is approved, is not revoked and the age has passed. A strict majority can revoke a root through `revokeRoot`, which binds to `revokeDigest` and is permanent for that root.

### Committee rotation

A strict majority of the current committee rotates to a new one through `reconfigure`, which binds to `configDigest`. A member that is new to the committee first proves it holds its key by signing the configuration digest, recorded through `provePossession`. A retained member keeps its key and needs no new proof. Rotation increments the epoch, which retires every signature bound to the old epoch.

### Inclusion

A consumer proves a message with a Merkle proof against an approved root. Leaves are hashed under a leaf prefix and internal nodes under a node prefix so a leaf can never be read as a node, and the proof depth is bounded. `isIncluded(root, leaf, index, proof)` is true only when the root is approved and the proof folds to it.

### Governance dependency

The TVM SLH-DSA verification path is gated by the TIP-899 governance proposal `ALLOW_TVM_SLH_DSA`, number 1003. A guard in post quantum mode is usable on a network once that proposal is active. Until then the guard deploys and holds its committee but approves nothing, by the fail closed rule above.

## Rationale

A stateless scheme is the correct choice for a committee that must stay available, because it removes the one time key hazard that dominates the operational risk of a stateful scheme, and it removes key exhaustion. SLH-DSA-SHA2-128s is chosen over 128f because its signature is smaller, 7856 bytes against 17088, and its on chain verification is faster, so it is better on both counts that matter on chain. Its slower signing is off chain and happens once per root, so it does not touch the hot path.

Verification runs in the native precompile rather than in contract code, so the guard uses one audited implementation with a fixed metered cost rather than a hashing routine in the TVM. Approval needs a strict majority, not a single key. Every digest binds the chain, the guard, the domain and the epoch, so no attestation is portable. The guard has no owner and no upgrade path, so there is nothing to seize or swap.

## Backwards Compatibility

This proposal adds a new contract standard and breaks nothing. It depends on TIP-899 and its SLH-DSA precompile and governance proposal 1003. A guard deployed before 1003 is active is inert until activation and never approves in the meantime.

## Security Considerations

The guard fails closed. A signature that does not verify, a committee that falls short of a strict majority, a revoked root, a root inside its minimum age and a precompile that is not active all leave the root unusable. No path approves a root on a result the guard did not read as a one word.

A stateless scheme removes the leaf reuse hazard of a stateful one, so there is no equivocation by key reuse to detect and no high water mark to protect. A misbehaving member is removed by a quorum rotation. Signatures are larger than a stateful leaf, so calldata and verify energy scale with the committee size, which the guard bounds through a maximum committee size and an energy budget on the strict majority. Replay is closed by the chain, guard, domain and epoch binding. The minimum root age gives a revocation window before a root acts.

## Test Cases

A reference committee of three with a threshold of two was exercised end to end. The committee tool produced SLH-DSA-SHA2-128s keys, 32 byte public keys and 7856 byte signatures, and signed the exact `rootDigest` the contract computes. The signatures verified under BouncyCastle 1.84, the library the TIP-899 precompile runs, and a tampered digest was rejected. The same signatures produced by OpenSSL verified under BouncyCastle and the reverse direction held, so two independent FIPS 205 implementations agree in both directions, eight of eight valid and eight of eight tampered cases rejected. The guard logic, quorum, ascending order, unknown signer, invalid signature, revocation, minimum root age and Merkle inclusion, passed against the precompile ABI on a local EVM, and every rejection reverted.

On chain cost for a committee of three with a threshold of two is sixty thousand energy for the two verifications, with calldata of the two signatures. Verification measured sub millisecond per signature in the precompile engine.

## Implementation

A reference implementation is published at `github.com/Quantova/bridge-guard-tron`. It contains the guard contract, the committee tool, the conformance gate across OpenSSL and BouncyCastle, the benchmark and the end to end proof described above. The SLH-DSA verify precompile at `0x0200001b` and its governance proposal 1003 are introduced by TIP-899 and implemented in java-tron pull request 7150 at `github.com/tronprotocol/java-tron/pull/7150`. The Ethereum member of the same family is ERC-8443, authored by Quantova and merged into the Ethereum ERC repository.

## Copyright

Copyright and related rights waived via [CC0](LICENSE.md).
