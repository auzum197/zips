    ZIP: Unassigned
    Title: Orchard Address Signatures
    Owners: Darío Paz <dorianvp@auzum197.com>
    Status: Draft
    Category: Standards / Wallet
    Created: 2026-11-09
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/???>
    Pull-Request: <https://github.com/zcash/zips/pull/???>


# Terminology

The key words "MUST", "MUST NOT", and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in
all capitals.

The character § is used when referring to sections of the Zcash Protocol
Specification. [^protocol]

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

The terms below are to be interpreted as follows:

Orchard address
:   An Orchard raw payment address $(\mathsf{d}, \mathsf{pk_d})$ as defined in
    § 5.6.4.2 ‘Orchard Raw Payment Addresses’ [^protocol-orchardpaymentaddrencoding],
    or the Orchard Receiver (Typecode $\mathtt{0x03}$) of a Unified Address
    [^zip-0316].

Spend authority
:   Knowledge of the spend authorizing key $\mathsf{ask}$ for the full viewing key
    that derives an Orchard address.

Receive authority
:   Knowledge of the Orchard incoming viewing key $\mathsf{ivk}$ that derives an
    Orchard address [^protocol-orchardkeycomponents]. Any party with the incoming
    viewing key, full viewing key, unified viewing key [^zip-0316], or spending
    key has receive authority.

Address signature circuit
:   The Halo 2 circuit of the spend-authority scheme that proves the
    [Address signature statement].


# Abstract

This ZIP specifies two signature schemes that bind a message to an Orchard
address without an on-chain transaction.

A spend-authority signature proves spend authority for an address, serving the
same role for Orchard addresses as ZIP 304 [^zip-0304] serves for Sapling
addresses. It consists of a randomized spend validating key $\mathsf{rk}$, a
Halo 2 proof that $\mathsf{rk}$ is a randomization of the address's spend
validating key, and a RedPallas signature on the message under $\mathsf{rk}$.
The proof uses a dedicated Halo 2 circuit that proves a subset of the Orchard
Action statement's conditions. A signature is 2,881 bytes long.

A receive-authority signature proves knowledge of the incoming viewing key for
an address. It is a Schnorr signature using the address's diversified base
$\mathsf{g_d}$ and public key $\mathsf{pk_d}$. A signature is 65 bytes long,
does not require a circuit, and can be produced by a watch-only wallet. It does
not prove spend authority, because anyone with the incoming viewing key can
produce one.


# Motivation

Users can prove control of a transparent address with Bitcoin-style
`signmessage`, and of a Sapling address with ZIP 304 [^zip-0304]. Orchard
addresses do not have an equivalent mechanism, even though the Ironwood pool
[^zip-0229], which uses Orchard addresses, contains most shielded funds.

Off-chain address proofs are useful in situations that do not involve a payment:
signing in to a service, confirming a withdrawal address with an exchange,
publishing a donation address with a verifiable link to a known identity, or
signing a statement. Today, applications rely on workarounds such as an on-chain
payment with a memo (which requires a fee, block confirmation, and on-chain
footprint for every proof) or a signature from a transparent or unrelated key
(which proves nothing about a shielded address).

A viewing key cannot authorize spends and may be shared with watch-only wallets,
auditors, or sync servers. Proving the ability to spend from an address requires
a spend-authority signature. The spend-authority scheme is also intended to
serve as the optional address proof in a future Orchard version of ZIP 311
payment disclosures [^zip-0311].

An off-chain proof about an address does not always need to show spend
authority. Confirming that a recipient can receive funds, linking a later post
to a published donation address, or binding a sign-in session to an address only
requires receive authority. Requiring the spending key excludes watch-only
wallets and servers that do not hold spending keys, and forces unnecessary access
to cold storage. With a challenge included in the message, a receive-authority
signature provides the same assurance as an on-chain memo challenge in 65 bytes
off-chain.


# Privacy Implications

Verifying an address signature requires revealing the signed message and the
signer's Orchard address (only the Orchard Receiver when derived from a Unified
Address). The signature itself reveals no other information about the signer's
key material or other diversified addresses of the same wallet.

For spend-authority signatures, deriving the randomized spend validating key
with a fresh randomizer for each signature prevents a party without the wallet's
viewing keys from linking signatures across different diversified addresses.

For receive-authority signatures, any party holding the incoming viewing key can
produce signatures for any address derived from that key that are
indistinguishable from the wallet owner's.

A requester could ask a wallet to sign for a list of candidate addresses and
learn from the responses which of them belong to the wallet. The wallet rules in
[Signer and verifier requirements] mitigate this probing attack.


# Requirements

* **Completeness:** Any party with the spending key (for spend authority) or
  incoming viewing key (for receive authority) can produce a valid signature for
  any message and any Orchard address derived from that key, in either the
  external or internal scope.
* **Unforgeability:** Without spend authority, forging a spend-authority
  signature is infeasible even given the full viewing key and chosen-message
  signatures. Without $\mathsf{ivk}$, forging a receive-authority signature is
  infeasible even after observing chosen-message signatures for the same or
  other addresses derived from that key.
* **Non-malleability:** Without the signing key, it is infeasible to derive a
  distinct valid signature encoding for the same address and message from an
  existing signature.
* **Key privacy and diversifier unlinkability:** A signature reveals no key
  material beyond the proven statement. Without the signer's viewing keys,
  signatures for different diversified addresses of one wallet are
  indistinguishable from signatures produced by different wallets.
* **Scheme and domain separation:** A signature of one scheme cannot parse or
  verify as a signature of the other scheme, and a valid signature cannot verify
  for another network or version, or as a transaction spend authorization
  signature.
* **Deployment:** Neither scheme requires a trusted setup or a consensus change.
  Receive-authority signing and verification do not require a zero-knowledge
  proof.


# Non-requirements

* The schemes do not prove ownership of funds or notes, nor control of
  transparent or Sapling Receivers of a Unified Address.
* The schemes do not provide freshness or context binding. A signature remains
  valid for its message indefinitely. Applications requiring single-session
  validity include a challenge and service identifier in the signed message.
* Receive-authority signatures do not prove spend authority and do not provide
  revocation once a viewing key has been shared.


# Specification

This ZIP specifies two schemes:

* [Spend-authority signatures] prove spend authority.
* [Receive-authority signatures] prove receive authority.

## Common definitions

### Parameters

Each scheme has its own $\mathsf{version}$, a single byte. This ZIP defines
$\mathsf{version} = 1$ for both schemes.

$coinType$ is the 4-byte little-endian encoding of the SLIP 44 [^slip-0044]
coin type in its index form, not its hardened form: 133 for Mainnet and 1 for
Testnet.

$\mathsf{BLAKE2b\text{-}256}(p, x)$ and $\mathsf{BLAKE2b\text{-}512}(p, x)$
refer to unkeyed BLAKE2b in sequential mode, with output lengths of 32 and 64
bytes respectively, 16-byte personalization string $p$, and input $x$, as
defined in § 5.4.1.2 ‘BLAKE2 Hash Functions’ [^protocol-concreteblake2].

$r_{\mathbb{P}}$ is the order of the Pallas curve and $q_{\mathbb{P}}$ is the
order of its base field, as defined in § 5.4.9.6 ‘Pallas and Vesta’
[^protocol-pallasandvesta].

$msg$ is the message, an arbitrary byte sequence.

### Address encoding

The address is encoded as the 43-byte Orchard raw payment address
$\mathsf{addr} = \mathsf{LEBS2OSP}_{88}(\mathsf{d}) \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{pk_d}))$
as specified in § 5.6.4.2 ‘Orchard Raw Payment Addresses’
[^protocol-orchardpaymentaddrencoding].

When the signer or verifier is given a Unified Address, it MUST extract the
Orchard Receiver as specified in ZIP 316 [^zip-0316] and use that Receiver as
$\mathsf{addr}$. If the Unified Address has no Orchard Receiver, signing and
verification fail.

### Text encoding

When an address signature is encoded in a human-readable format,
implementations SHOULD use the scheme's text prefix followed by the standard
Base64 encoding [^RFC4648] of the raw signature. The Base64 encoding MUST be
canonical and MUST include padding.

A parser for a scheme MUST reject any encoded string that does not start with
that scheme's text prefix, including one starting with the other scheme's
prefix.

## Spend-authority signatures

### Spend-authority parameters

$\ell_\pi$ is the length in bytes of a proof for the Address signature circuit
of the given $\mathsf{version}$. It is fixed for each $\mathsf{version}$.

For version 1, $\ell_\pi = 2784$, and the raw encoding of a signature is 2,881
bytes.

### Address signature statement

A valid instance of an Address signature statement, $\pi$, assures that given
a primary input:

* $\mathsf{g_d} ⦂ \mathbb{P}^*$
* $\mathsf{pk_d} ⦂ \mathbb{P}^*$
* $\mathsf{rk} ⦂ \mathsf{SpendAuthSig^{Orchard}.Public}$

the prover knows an auxiliary input:

* $\mathsf{ak}^{\mathbb{P}} ⦂ \mathbb{P}^*$
* $\alpha ⦂ \{ 0 .. 2^{\ell^{\mathsf{Orchard}}_{\mathsf{scalar}}}-1 \}$
* $\mathsf{nk} ⦂ \mathbb{F}_{q_{\mathbb{P}}}$
* $\mathsf{rivk} ⦂ \mathsf{Commit^{ivk}.Trapdoor}$

such that the following conditions hold:

**Spend authority** $\hspace{0.5em} \mathsf{rk} = \mathsf{SpendAuthSig^{Orchard}.RandomizePublic}(\alpha, \mathsf{ak}^{\mathbb{P}})$.

**Diversified address integrity** $\hspace{0.5em} \mathsf{ivk} = \bot$ or
$\mathsf{pk_d} = [\mathsf{ivk}]\, \mathsf{g_d}$ where
$\mathsf{ivk} = \mathsf{Commit^{ivk}_{rivk}}(\mathsf{Extract}_{\mathbb{P}}(\mathsf{ak}^{\mathbb{P}}), \mathsf{nk})$.

Both conditions are identical to the conditions of the same name in the Action
statement [^protocol-actionstatement], with $\mathsf{g_d}$ and $\mathsf{pk_d}$
moved from the auxiliary input to the primary input.

The following requirements on the circuit apply:

* Primary and auxiliary inputs MUST be constrained to have the types specified.
  In particular, $\mathsf{g_d}$, $\mathsf{pk_d}$, and $\mathsf{ak}^{\mathbb{P}}$
  cannot be $\mathcal{O}_{\mathbb{P}}$.
* The primary input is encoded as the following sequence of type
  $\mathbb{F}_{q_{\mathbb{P}}}^{[6]}$, using the coordinate extractors $x$ and
  $y$ defined in § 5.4.9.7 ‘Coordinate Extractor for Pallas’
  [^protocol-concreteextractorpallas]:
  $\big[\, x(\mathsf{g_d}), y(\mathsf{g_d}), x(\mathsf{pk_d}), y(\mathsf{pk_d}), x(\mathsf{rk}), y(\mathsf{rk}) \,\big]$.
* The decomposition of $\mathsf{ivk}$ used for the scalar multiplication
  $[\mathsf{ivk}]\, \mathsf{g_d}$ MUST be canonical, as for the Action circuit.
* The base point of the variable-base scalar multiplication
  $[\mathsf{ivk}]\, \mathsf{g_d}$ MUST be constrained to equal the primary input
  $\mathsf{g_d}$.

The proving system is Halo 2 [^protocol-halo2] instantiated with the Pallas
and Vesta curves [^protocol-pallasandvesta], as for the Action circuit. The
verifying key for each $\mathsf{version}$ is determined by the circuit
description of that version.

TODO: pin the circuit description, a digest of the verifying key for version 1,
and test vectors.

### Spend-authority signature encoding

The raw encoding of a spend-authority signature is

$\mathsf{version} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{rk})) \,\|\, \sigma \,\|\, \pi$

where $\sigma$ is the 64-byte encoding of a $\mathsf{SpendAuthSig^{Orchard}}$
signature [^protocol-concretespendauthsig] and $\pi$ is the $\ell_\pi$-byte
Halo 2 proof. The raw encoding is $97 + \ell_\pi$ bytes long.

The text prefix of a spend-authority signature is `ZOrchAddrSig:` (see
[Text encoding]).

### Spend-authority message digest

Given $\mathsf{version}$, $coinType$, $\mathsf{addr}$, $\mathsf{rk}$, $\pi$,
and the message $msg$, let

$digest = \mathsf{BLAKE2b\text{-}256}(\texttt{“ZOrchAddrSig”} \,\|\, coinType,\; \mathsf{version} \,\|\, \mathsf{addr} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{rk})) \,\|\, \pi \,\|\, msg)$.

The personalization is the 12-byte ASCII string `ZOrchAddrSig` followed by the
4-byte $coinType$, for a total of 16 bytes. All fields preceding $msg$ have
fixed lengths for a given $\mathsf{version}$, ensuring an unambiguous hash
input.

### Spend-authority signing

The inputs to the signing algorithm are:

* the Orchard full viewing key components $(\mathsf{ak}^{\mathbb{P}}, \mathsf{nk}, \mathsf{rivk})$
  for the scope (external or internal [^zip-0032]) that derives the address,
* the corresponding spend authorizing key $\mathsf{ask}$,
* the address $(\mathsf{d}, \mathsf{pk_d})$,
* $coinType$, and
* the message $msg$.

The signature is created as follows:

1. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$
   [^protocol-concretediversifyhash].
2. Let $\mathsf{ivk} = \mathsf{Commit^{ivk}_{rivk}}(\mathsf{Extract}_{\mathbb{P}}(\mathsf{ak}^{\mathbb{P}}), \mathsf{nk})$.
   If $\mathsf{ivk} \in \{0, \bot\}$ or $\mathsf{pk_d} \neq [\mathsf{ivk}]\, \mathsf{g_d}$,
   abort. The address does not belong to this key.
3. Let $\alpha \leftarrow \mathsf{SpendAuthSig^{Orchard}.GenRandom}()$.
   $\alpha$ MUST be sampled freshly for each signature from a cryptographically
   secure source, and MUST NOT be accepted from the requester or caller.
4. Let $\mathsf{rk} = \mathsf{SpendAuthSig^{Orchard}.RandomizePublic}(\alpha, \mathsf{ak}^{\mathbb{P}})$.
   If $\mathsf{rk} = \mathcal{O}_{\mathbb{P}}$, go back to step 3.
5. Let $\pi$ be a proof of the Address signature statement for version 1 with
   primary input $(\mathsf{g_d}, \mathsf{pk_d}, \mathsf{rk})$ and auxiliary
   input $(\mathsf{ak}^{\mathbb{P}}, \alpha, \mathsf{nk}, \mathsf{rivk})$.
6. Let $digest$ be computed as in [Spend-authority message digest] with
   $\mathsf{version} = 1$.
7. Let $\mathsf{rsk} = \mathsf{SpendAuthSig^{Orchard}.RandomizePrivate}(\alpha, \mathsf{ask})$.
8. Let $T$ be 32 bytes from a cryptographically secure random source. $T$ MUST
   be sampled freshly for each signature. For $i \in \{0, 1\}$, let
   $B_i = \mathsf{BLAKE2b\text{-}512}(\texttt{“ZOrchAddrSigNonc”},\; [i] \,\|\, \mathsf{I2LEOSP}_{256}(\mathsf{rsk}) \,\|\, T \,\|\, digest)$,
   where $[i]$ is one byte. Let $T'$ be the first 80 bytes of $B_0 \,\|\, B_1$.
9. Let $\sigma = \mathsf{SpendAuthSig^{Orchard}.Sign}_{\mathsf{rsk}}(digest)$,
   where the signing algorithm uses $T'$ as its 80-byte random byte sequence $T$
   [^protocol-concretereddsa].
10. Return $(1, \mathsf{rk}, \sigma, \pi)$.

Steps 1 to 6 require only the full viewing key and $\alpha$. Steps 7 to 9
require $\mathsf{ask}$, $\alpha$, and $digest$.

### Spend-authority verification

The inputs to the verification algorithm are the address $\mathsf{addr}$,
$coinType$, the message $msg$, and the raw encoding of a spend-authority
signature. The verifier proceeds as follows, returning false if any step fails:

1. Parse the first byte as $\mathsf{version}$. If $\mathsf{version}$ is not a
   version that this ZIP defines for the spend-authority scheme, return false.
   If the length of the encoding is not $97 + \ell_\pi$ for that version, return
   false.
2. Parse $\mathsf{addr}$ by setting $\mathsf{d} = \mathsf{LEOS2BSP}_{88}$ of
   bytes 0 to 10 and $\mathsf{pk_d} = \mathsf{abst}_{\mathbb{P}}(\mathsf{LEOS2BSP}_{256}(b_{\mathsf{pk}}))$
   where $b_{\mathsf{pk}}$ is bytes 11 to 42. If $\mathsf{pk_d}$ is $\bot$ or
   $\mathcal{O}_{\mathbb{P}}$, return false.
3. Let $b_{\mathsf{rk}}$ be bytes 1 to 32, $\sigma$ be bytes 33 to 96, and $\pi$
   be bytes 97 to $96 + \ell_\pi$ of the signature encoding. Let
   $\mathsf{rk} = \mathsf{abst}_{\mathbb{P}}(\mathsf{LEOS2BSP}_{256}(b_{\mathsf{rk}}))$.
   If $\mathsf{rk}$ is $\bot$ or $\mathcal{O}_{\mathbb{P}}$, or if
   $b_{\mathsf{rk}}$ is not canonical, return false.
4. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.
5. Let $digest$ be computed as in [Spend-authority message digest].
6. If $\mathsf{SpendAuthSig^{Orchard}.Validate}_{\mathsf{rk}}(digest, \sigma) = 0$,
   return false.
7. Verify $\pi$ with the verifying key for $\mathsf{version}$ and primary input
   $(\mathsf{g_d}, \mathsf{pk_d}, \mathsf{rk})$. If verification fails, return
   false.
8. Return true.

## Receive-authority signatures

### Receive-authority parameters

Let $H^*(x) = \mathsf{LEOS2IP}_{512}(\mathsf{BLAKE2b\text{-}512}(\texttt{“ZcashRecvSigHash”}, x)) \bmod r_{\mathbb{P}}$.

### Receive-authority statement

A receive-authority signature for the address $(\mathsf{d}, \mathsf{pk_d})$
proves knowledge of a scalar $x ⦂ \{ 1 .. r_{\mathbb{P}}-1 \}$ such that

$\mathsf{pk_d} = [x]\, \mathsf{g_d}$ where $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.

Because $\mathsf{g_d}$ has prime order $r_{\mathbb{P}}$, the discrete logarithm
$x$ is unique. For a protocol-derived address [^protocol-orchardkeycomponents],
$x = \mathsf{ivk} < q_{\mathbb{P}}$. The signature does not prove that
$x < q_{\mathbb{P}}$ or that $x$ is an output of $\mathsf{Commit^{ivk}}$. That
omission does not weaken receive authority: any party knowing $x$ satisfying
$\mathsf{pk_d} = [x]\, \mathsf{g_d}$ can still decrypt notes sent to that
address.

### Receive-authority signature encoding

The raw encoding of a receive-authority signature is the 65-byte string

$\mathsf{version} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(R)) \,\|\, \mathsf{I2LEOSP}_{256}(s)$.

The text prefix of a receive-authority signature is `ZOrchRecvSig:` (see
[Text encoding]).

### Receive-authority message digest

Given $\mathsf{version}$, $coinType$, $\mathsf{addr}$, and the message $msg$,
let

$digest = \mathsf{BLAKE2b\text{-}256}(\texttt{“ZOrchRecvSig”} \,\|\, coinType,\; \mathsf{version} \,\|\, \mathsf{addr} \,\|\, msg)$.

The personalization is the 12-byte ASCII string `ZOrchRecvSig` followed by the
4-byte $coinType$, for a total of 16 bytes.

### Receive-authority signing

The inputs to the signing algorithm are:

* an Orchard incoming viewing key $\mathsf{ivk}$ for the scope (external or
  internal [^zip-0032]) that derives the address,
* the address $(\mathsf{d}, \mathsf{pk_d})$,
* $coinType$, and
* the message $msg$.

A signer that has a full viewing key, a unified viewing key, or a spending key
MUST first derive $\mathsf{ivk}$ for the address's scope as specified in
§ 4.2.3 ‘Orchard Key Components’ [^protocol-orchardkeycomponents].

The signature is created as follows:

1. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$
   [^protocol-concretediversifyhash]. If $\mathsf{pk_d} \neq [\mathsf{ivk}]\, \mathsf{g_d}$,
   abort. The address does not belong to this key.
2. Let $digest$ be computed as in [Receive-authority message digest] with
   $\mathsf{version} = 1$.
3. Let $T$ be 32 bytes from a cryptographically secure random source. $T$ MUST
   be sampled freshly for each signature and MUST NOT be accepted from a
   caller.
4. Let $k = H^*(\mathtt{0x00} \,\|\, T \,\|\, \mathsf{I2LEOSP}_{256}(\mathsf{ivk}) \,\|\, digest)$.
   If $k = 0$, go back to step 3.
5. Let $R = [k]\, \mathsf{g_d}$.
6. Let $c = H^*(\mathtt{0x01} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(R)) \,\|\, \mathsf{addr} \,\|\, digest)$.
7. Let $s = (k + c \cdot \mathsf{ivk}) \bmod r_{\mathbb{P}}$.
8. Return $(1, R, s)$.

Implementations MUST compute $[\mathsf{ivk}]\, \mathsf{g_d}$,
$[k]\, \mathsf{g_d}$, and $s$ in constant time with respect to $k$ and
$\mathsf{ivk}$.

### Receive-authority verification

The inputs to the verification algorithm are the address $\mathsf{addr}$,
$coinType$, the message $msg$, and the raw encoding of a receive-authority
signature. The verifier proceeds as follows, returning false if any step fails:

1. If the encoding is not 65 bytes long, return false. Parse the first byte
   as $\mathsf{version}$. If it is not a version that this ZIP defines for the
   receive-authority scheme, return false.
2. Parse $\mathsf{addr}$ by setting $\mathsf{d} = \mathsf{LEOS2BSP}_{88}$ of
   bytes 0 to 10 and $\mathsf{pk_d} = \mathsf{abst}_{\mathbb{P}}(\mathsf{LEOS2BSP}_{256}(b_{\mathsf{pk}}))$
   where $b_{\mathsf{pk}}$ is bytes 11 to 42. If $\mathsf{pk_d}$ is $\bot$ or
   $\mathcal{O}_{\mathbb{P}}$, return false.
3. Let $b_R$ be bytes 1 to 32 of the signature encoding and
   $R = \mathsf{abst}_{\mathbb{P}}(\mathsf{LEOS2BSP}_{256}(b_R))$. If $R$ is
   $\bot$ or $\mathcal{O}_{\mathbb{P}}$, or if $b_R$ is not canonical, return
   false.
4. Decode $s$ from bytes 33 to 64 of the signature encoding using
   $\mathsf{LEOS2IP}_{256}$. If $s \geq r_{\mathbb{P}}$, return false.
5. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.
6. Let $digest$ be computed as in [Receive-authority message digest], and let
   $c = H^*(\mathtt{0x01} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(R)) \,\|\, \mathsf{addr} \,\|\, digest)$.
7. If $[s]\, \mathsf{g_d} = R + [c]\, \mathsf{pk_d}$, return true. Otherwise
   return false.

## Signer and verifier requirements

A verifier MUST decide whether it requires spend authority or receive authority
before it parses a signature. An interface that verifies signatures MUST take
the required authority as an input, and MUST NOT accept a receive-authority
signature where spend authority is required.

A wallet MUST sign only for an address that its user selected or explicitly
approved. It MUST NOT sign for a requester-supplied address without user
approval, and any refusal MUST NOT reveal whether a supplied address belongs to
the wallet.


# Rationale

## Spend-authority design

Reusing the Orchard Action circuit with a synthetic note would avoid new circuit
code, but the Action statement includes a 32-level Merkle path, note and value
commitments, and a nullifier that an address signature does not use. A dedicated
circuit keeps only the spend-authority and diversified-address-integrity
conditions. Omitting the nullifier avoids ZIP 304's linkability across
signatures for the same address [^zip-0304], and a distinct verifying key
separates address proofs from transaction proofs. Because Halo 2 requires no
trusted setup, deploying a dedicated circuit needs only a software update rather
than a parameter ceremony.

Halo 2 IPA proof size depends primarily on the number of columns and polynomial
openings rather than on the number of rows. Implementing the two conditions with
the Action circuit's 10-advice-column, two-lookup gadgets yields a 4,224-byte
proof (compared with 4,992 bytes for a single-Action proof in the `orchard`
crate [^orchard-crate]). Version 1 instead uses a narrow layout with three
advice columns and one lookup argument, reducing the proof to 2,784 bytes. A
machine-checked Lean 4 soundness proof for this narrow circuit is available
separately [^lean-soundness].

Because $\mathsf{d}$ is public, $\mathsf{g_d}$ can be computed outside the
circuit without loss of privacy, avoiding an in-circuit hash-to-curve gadget.
Keeping $msg$ outside the circuit avoids hashing arbitrary-length messages
in-circuit. The RedPallas signature binds $msg$ and $\pi$ to $\mathsf{rk}$ via
$digest$ (as in ZIP 304). Deriving $\mathsf{rk}$ from $\mathsf{ak}^{\mathbb{P}}$
with a fresh $\alpha$ avoids exposing $\mathsf{ak}^{\mathbb{P}}$, which is
shared across all diversified addresses of a wallet.

Keeping the $\mathsf{ivk} = \bot$ case in Diversified address integrity matches
the Action statement, allowing incomplete point addition and reuse of the
Sinsemilla security analysis [^protocol-sinsemillasecurity]. The case
$\mathsf{ivk} = 0$ is already excluded because $\mathsf{pk_d} \neq \mathcal{O}_{\mathbb{P}}$.

Hedging the RedPallas signing randomizer $T'$ with $\mathsf{rsk}$ and $digest$
prevents a predictable RNG from leaking $\mathsf{rsk}$ (and $\mathsf{ask}$
itself if $\alpha$ is also predictable).

## Receive-authority design

Because $\mathsf{pk_d} = [\mathsf{ivk}]\, \mathsf{g_d}$ is a direct discrete
logarithm relation, a Schnorr signature proves knowledge of $\mathsf{ivk}$
without a circuit. RedPallas cannot be reused directly because its base point is
fixed, whereas $\mathsf{g_d}$ varies per address.

Including the full $\mathsf{addr}$ in the challenge $c$ binds both
$\mathsf{g_d}$ (via $\mathsf{d}$) and $\mathsf{pk_d}$, preventing cross-address
reinterpretation. Hedging the nonce $k$ with $\mathsf{ivk}$ and $digest$ in
addition to $T$ prevents a repeated $T$ from leaking $\mathsf{ivk}$ across
different messages.

## Security considerations

### Spend-authority security

Security relies on assumptions Orchard already makes: Halo 2 knowledge soundness
and zero knowledge, strong unforgeability of RedPallas under re-randomized keys
with adversary-chosen randomizers [^protocol-abstractsigrerand], binding of
$\mathsf{Commit^{ivk}}$ [^protocol-concretesinsemillacommit], and collision
resistance of BLAKE2b-256. Covering $\mathsf{version}$, $\mathsf{addr}$,
$\mathsf{rk}$, $\pi$, and $msg$ in $digest$, together with strong unforgeability
of RedPallas, prevents signature malleability. Distinct BLAKE2b personalizations
(`ZOrchAddrSig` with $coinType$) provide domain separation from ZIP 244
[^zip-0244] transaction digests and across networks, while the dedicated
verifying key separates address proofs from Orchard Action proofs. Two aspects
of the formal unforgeability argument remain open for independent review: Halo 2
simulation extractability in the presence of honest proofs, and strong
unforgeability under negated keys $-\mathsf{ak}^{\mathbb{P}}$ (since
$\mathsf{Commit^{ivk}}$ commits only to the $x$-coordinate
$\mathsf{Extract}_{\mathbb{P}}(\mathsf{ak}^{\mathbb{P}})$).

### Receive-authority security

Security relies on hardness of the discrete logarithm on Pallas, random-oracle
behavior of $H^*$ and $\mathsf{DiversifyHash^{Orchard}}$, and collision
resistance of BLAKE2b-256. Requiring a canonical encoding of $R$ and
$s < r_{\mathbb{P}}$, together with binding $R$, $\mathsf{addr}$, and $digest$
in $c$, prevents malleability. Separate raw lengths and text prefixes prevent
cross-scheme parsing, and distinct personalizations (`ZOrchRecvSig` with
$coinType$, `ZcashRecvSigHash`) separate receive-authority signatures from
spend-authority signatures, RedPallas [^protocol-concretereddsa], and other
networks. $\mathsf{ivk}$ is also the $\mathsf{KA^{Orchard}}$ note-decryption key
[^protocol-concreteorchardkeyagreement]. Receive-authority signatures do not
weaken key agreement because they can be simulated without $\mathsf{ivk}$.
Unforgeability in the presence of a decryption oracle (under a gap
discrete-logarithm assumption with varying bases $\mathsf{g_d}$) remains open
for independent review.

### Combined use

A formal analysis of a wallet producing both spend-authority and
receive-authority signatures under the same spending key remains open for
independent review.


# Reference implementation

TBD.


# Acknowledgements

AI tools were used in the preparation of this ZIP:

* Claude Fable 5.2 (Anthropic) drafted and edited the text.
* Claude Mythos 5.2 (Anthropic) performed an adversarial review of the drafts.
* Abliterated Large v2 (abliteration.ai, model `abliterated-model-large-v2`, an
  abliterated variant of GLM-5.3) performed an adversarial review of the drafts.

The Owner is the sole responsible author.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.9.1 [NU7] or later](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-abstractsigrerand]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 4.1.7.1: Signature with Re-Randomizable Keys](protocol/protocol.pdf#abstractsigrerand)

[^protocol-orchardkeycomponents]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 4.2.3: Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^protocol-actionstatement]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 4.18.4: Action Statement (Orchard)](protocol/protocol.pdf#actionstatement)

[^protocol-concreteblake2]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.1.2: BLAKE2 Hash Functions](protocol/protocol.pdf#concreteblake2)

[^protocol-concretediversifyhash]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.1.6: DiversifyHash Sapling and DiversifyHash Orchard Hash Functions](protocol/protocol.pdf#concretediversifyhash)

[^protocol-sinsemillasecurity]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.1.9: Sinsemilla Hash Function — Security argument](protocol/protocol.pdf#sinsemillasecurity)

[^protocol-concreteorchardkeyagreement]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.5.5: Orchard Key Agreement](protocol/protocol.pdf#concreteorchardkeyagreement)

[^protocol-concretereddsa]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.7: RedDSA, RedJubjub, and RedPallas](protocol/protocol.pdf#concretereddsa)

[^protocol-concretespendauthsig]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.7.1: Spend Authorization Signature (Sapling and Orchard)](protocol/protocol.pdf#concretespendauthsig)

[^protocol-concretesinsemillacommit]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.8.4: Sinsemilla commitments](protocol/protocol.pdf#concretesinsemillacommit)

[^protocol-pallasandvesta]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.9.6: Pallas and Vesta](protocol/protocol.pdf#pallasandvesta)

[^protocol-concreteextractorpallas]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.9.7: Coordinate Extractor for Pallas](protocol/protocol.pdf#concreteextractorpallas)

[^protocol-halo2]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.10.3: Halo 2](protocol/protocol.pdf#halo2)

[^protocol-orchardpaymentaddrencoding]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0244]: [ZIP 244: Transaction Identifier Non-Malleability](zip-0244.rst)

[^zip-0304]: [ZIP 304: Sapling Address Signatures](zip-0304.rst)

[^zip-0311]: [ZIP 311: Zcash Payment Disclosures](zip-0311.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^slip-0044]: [SLIP-0044: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

[^RFC4648]: [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)

[^orchard-crate]: [orchard 0.14.0, src/circuit.rs](https://docs.rs/crate/orchard/0.14.0/source/src/circuit.rs)

[^lean-soundness]: [Soundness of the Orchard address signature circuit, in Lean 4](https://github.com/auzum197/orchard-address-signatures-lean)
