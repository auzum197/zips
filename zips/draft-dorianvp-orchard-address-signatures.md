    ZIP: Unassigned
    Title: Orchard Address Signatures: Spend Authority and Receive Authority
    Owners: Darío Paz <dorianvp@auzum197.com>
    Status: Draft
    Category: Standards / Wallet
    Created: 2026-11-09
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/???>
    Pull-Request: <https://github.com/zcash/zips/pull/???>


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to be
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
    [^zip-0316]. The Orchard pool and the Ironwood pool both use the Orchard
    protocol, and the same address can receive notes in either pool.

Spend authority
:   Knowledge of the spend authorizing key $\mathsf{ask}$ for the full viewing key
    that derives an Orchard address.

Receive authority
:   Knowledge of the Orchard incoming viewing key $\mathsf{ivk}$ that derives an
    Orchard address [^protocol-orchardkeycomponents]. Any party that has the
    address's incoming viewing key, full viewing key, unified incoming or full
    viewing key [^zip-0316], or spending key has receive authority.

Spend-authority signature
:   The output of the signing algorithm in [Spend-authority signing]: a tuple
    $(\mathsf{version}, \mathsf{rk}, \sigma, \pi)$ that binds a message to an
    Orchard address and proves control of the spend authorizing key.

Receive-authority signature
:   The output of the signing algorithm in [Receive-authority signing]: a tuple
    $(\mathsf{version}, R, s)$ that binds a message to an Orchard address and
    proves knowledge of the address's incoming viewing key.

Address signature
:   A spend-authority signature or a receive-authority signature.

Address signature circuit
:   The Halo 2 circuit of the spend-authority scheme. It enforces the Address
    signature statement defined in [Address signature statement]. The
    receive-authority scheme has no circuit.


# Abstract

This ZIP specifies two signature schemes that bind a message to an Orchard
address without an on-chain transaction.

A spend-authority signature proves that the signer controls the spend authority
of the address. It consists of a randomized spend validating key $\mathsf{rk}$,
a Halo 2 proof that $\mathsf{rk}$ is a randomization of the spend validating key
of the address, and a RedPallas signature on the message under $\mathsf{rk}$.
The proof uses a dedicated circuit whose constraints are a subset of those of the
Orchard Action circuit, and it does not require a trusted setup. A signature is
2,881 bytes.

A receive-authority signature proves that the signer knows the incoming viewing
key of the address. It is a Schnorr signature with base $\mathsf{g_d}$, in which
the address is the public key. A signature is 65 bytes, does not require a
circuit, and can be produced by a watch-only wallet. It does not prove control of
funds, because every party that has the viewing key can produce one.

The two schemes use different encodings, hash personalizations, and text
prefixes. A verifier decides which kind of authority it requires before it
parses a signature.

A signature of either scheme does not reveal the signer's keys, and the
signatures that one wallet produces for different diversified addresses are
unlinkable. Verification is off-chain, and this ZIP does not change any
consensus rule.

The spend-authority scheme is the Orchard counterpart of ZIP 304 [^zip-0304] for
Sapling addresses. It can also be used as the optional address proof of ZIP 311
payment disclosures [^zip-0311].


# Motivation

Users have many reasons to prove control of an address that do not involve a
payment: signing in to a service, confirming a withdrawal address with an
exchange, publishing a donation address together with a verifiable connection to
a known identity, or signing a statement. Transparent addresses have
Bitcoin-style `signmessage`. Sapling addresses have ZIP 304 [^zip-0304], which
has been a Draft since 2020 and which wallets have not implemented. Orchard
addresses do not have an equivalent mechanism, although the Orchard and Ironwood
pools, which both use Orchard addresses, contain most shielded funds.

Applications that require such a proof today depend on workarounds. Some ask the
user for an on-chain payment with a memo, which requires a fee, is complete only
after a block is mined, and puts a transaction on chain for every proof. Others
ask for a signature from a transparent address, or from a key that is unrelated
to any Zcash address, and such a signature does not prove anything about a
shielded address.

## Motivation for spend-authority signatures

An earlier draft ZIP, in a pull request that is now closed [^pr-1154], proposed
Orchard address signatures that reuse the Orchard Action circuit with a synthetic
spend. The review of that pull request preferred a dedicated circuit that
contains only the relevant subset of the Action circuit, because it gives smaller
proofs and does not require a new parameter ceremony. This ZIP specifies that
approach.

A signature made with a full viewing key cannot replace the spend-authority
scheme. Users give full viewing keys to watch-only wallets, auditors, and sync
servers, and a signature that each of those parties can produce does not prove
that the signer controls the funds.

Payment disclosures are a second application. ZIP 311 [^zip-0311] allows the
sender of a Sapling spend to add an optional payment address proof to a
disclosure, and that proof is a ZIP 304 proof under the same $\mathsf{rk}$ as
the spend. ZIP 311 does not yet support Orchard, and an address proof that it
could use for an Orchard address does not exist. The spend-authority scheme is
designed to be that proof (see [Use with ZIP 311]).

## Motivation for receive-authority signatures

Many off-chain proofs about an address only have to show that the signer can
receive payments at it. A service that sends funds to a user wants assurance
that the user will see them. A user who publishes a donation address wants to
show that a later post was written by the same party. For many sign-in flows it
is sufficient to associate a session with an address.

A spend-authority signature can do all of this, but it has disadvantages. It
requires the spending key, which watch-only wallets, cold-storage setups, and
many server deployments do not have, and a hardware wallet user has to connect
the device. Its proof is several kilobytes and takes seconds to create.

An on-chain payment that sends a code to the user's address in a memo proves the
same receive authority. A receive-authority signature provides the same
assurance as that round trip, off-chain, in 65 bytes, and with any key that can
view the address.


# Privacy Implications

An address signature of either scheme reveals the Orchard address that it was
made for, and the message. It reveals no information about the signer's key
material other than the statement that it proves, and it does not reveal the
other diversified addresses of the same wallet.

A party that does not have the wallet's viewing keys cannot link the signatures
that the wallet produces for different diversified addresses.

A signature for a Unified Address reveals its Orchard Receiver and does not
reveal its other Receivers. A verifier that already knows the full Unified
Address does not learn anything new about the other Receivers from the
signature.

Signatures for the same address are linkable through the address, which the
verifier needs for verification.

A wallet reveals which addresses belong to it if it signs for an address that a
requester supplied, or if it tells the requester that it cannot sign for that
address. The rules in [Signer requirements] prevent this.

## Privacy implications of spend-authority signatures

A spend-authority signature does not reveal $\mathsf{ak}$, $\mathsf{nk}$,
$\mathsf{ivk}$, or any other diversified address of the same wallet.

Because $\mathsf{rk}$ is randomized again for each signature, a party that does
not have the wallet's viewing keys cannot link the wallet's signatures for
different diversified addresses. This depends on each $\alpha$ being
used for only one signature (see [Spend-authority signing]).

## Privacy implications of receive-authority signatures

A receive-authority signature does not reveal $\mathsf{ivk}$, $\mathsf{dk}$,
or any other key.

A party that has the viewing key can produce signatures that are
indistinguishable from the wallet owner's. Giving a viewing key to another party
therefore also gives that party the ability to produce receive-authority
signatures for the wallet's addresses.

A hardware wallet gives its viewing keys to the software on the host. Untrusted
software on the host can then produce receive-authority signatures for the
addresses of a hardware wallet without the device.


# Requirements

## Requirements for both schemes

Non-malleability: it is infeasible to derive a new valid signature from
existing signatures, for the same or for a different message or address.

Key privacy: a signature reveals no information about the signer's key material
other than the statement that it proves.

Diversifier unlinkability: a party that does not have the signer's viewing keys
cannot distinguish signatures for two addresses of one wallet from signatures
for addresses of two different wallets.

Scheme separation: a signature of one scheme is not valid as a signature of the
other scheme, and a parsing error cannot cause a verifier to accept a
receive-authority signature as a spend-authority signature.

Deployment: the schemes require neither a trusted setup nor a consensus change,
and they can be deployed as a library release.

## Requirements for the spend-authority scheme

Completeness: an honest party that has an Orchard spending key can produce a
signature that verifies for any message and for any Orchard address derived from
that key, in the external or the internal scope.

Unforgeability: without spend authority for an address, it is infeasible to
produce a signature that verifies for that address and for a message that the
signer did not sign. This applies even to an adversary that has the full viewing
key and can obtain signatures on messages of its choice.

Domain separation: a spend-authority signature is not valid as a transaction
authorization, as a signature on a different network, or as a signature of a
different version of this scheme, and vice versa.

Split signing: proving and signing can be performed by different devices, as for
transactions. A hardware wallet can then keep $\mathsf{ask}$ while another
device creates the proof. The signing device also has the full viewing key.

## Requirements for the receive-authority scheme

Completeness: any party that has the incoming viewing key of an address can
produce a signature that verifies for that address and for any message, in the
external or the internal scope.

Unforgeability: without the incoming viewing key of an address, it is infeasible
to produce a signature that verifies for that address and for a message that was
not signed with that key, even after seeing signatures on chosen messages for
other addresses of the same key.

Domain separation: a receive-authority signature is not valid as a
spend-authority signature, a RedPallas signature, a signature on a different
network, or a signature of a different version of this scheme, and vice versa.

Proof system: signing and verification do not require a zero-knowledge proof.


# Non-requirements

## Non-requirements for both schemes

The schemes do not prove control of the transparent or Sapling Receivers of a
Unified Address, and they do not prove that the signer generated the Unified
Address as a whole.

The schemes do not prove ownership of funds or notes.

The schemes do not provide freshness, and they do not bind a signature to a
context. A signature remains valid for its message indefinitely, and any party
that has a signature can present it to another party, as with ZIP 304
[^zip-0304]. An application that requires a signature for a single session or
service, such as a sign-in, includes a challenge from the verifier and the name
of the service in the message (see [Application requirements]).

The schemes are not secure against an adversary that can compute discrete
logarithms on Pallas, for example with a quantum computer. Transaction spend
authorization signatures have the same limitation.

## Non-requirements for the spend-authority scheme

The scheme proves control of spend authority. It does not prove identity: a
party that has two spending keys can sign for the addresses of both.

The scheme cannot be used with only an incoming viewing key or a full viewing
key. The receive-authority scheme exists for that purpose.

## Non-requirements for the receive-authority scheme

The scheme does not prove spend authority or control of funds. A verifier that
requires such a proof uses a spend-authority signature (see
[Verifier requirements]).

The scheme does not prove that the signer is the wallet owner, because wallet
owners give viewing keys to auditors, sync servers, and watch-only wallets.

The scheme does not provide revocation. A party that once had the viewing key
can sign for as long as it keeps a copy of the key.


# Specification

This ZIP specifies two schemes:

* [Spend-authority signatures] prove spend authority.
* [Receive-authority signatures] prove receive authority.

Each scheme has its own statement, raw encoding, hash personalizations, text
prefix, signing algorithm, and verification algorithm. A verification algorithm
rejects signatures of the other scheme. The definitions in
[Common definitions] and the requirements in [Verifier requirements],
[Signer requirements], and [Application requirements] apply to both schemes.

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
$\mathsf{addr} = \mathsf{I2LEOSP}_{88}(\mathsf{d}) \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{pk_d}))$
as specified in § 5.6.4.2 ‘Orchard Raw Payment Addresses’
[^protocol-orchardpaymentaddrencoding].

When the signer or verifier is given a Unified Address, it MUST extract the
Orchard Receiver as specified in ZIP 316 [^zip-0316] and use that Receiver as
$\mathsf{addr}$. If the Unified Address has no Orchard Receiver, signing and
verification fail.

### Text encoding

Each scheme defines a raw encoding of its signature and a text prefix.

When an address signature is encoded in a human-readable format,
implementations SHOULD use standard Base64 [^RFC4648] of the raw encoding,
prefixed by the text prefix of the scheme. The Base64 encoding MUST be canonical
and MUST have padding.

A parser for a scheme MUST reject a text that does not start with the text prefix
of that scheme, including a text that starts with the text prefix of the other
scheme.

The text prefix of each scheme, without its final `:`, is the same string as the
start of the personalization of the message digest of that scheme.

## Spend-authority signatures

### Spend-authority parameters

$\ell_\pi$ is the length in bytes of a proof for the Address signature circuit
of the given $\mathsf{version}$. It is fixed for each $\mathsf{version}$.

For version 1, $\ell_\pi = 2784$, and the raw encoding of a signature is 2881 bytes.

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
  This means that $\mathsf{g_d}$, $\mathsf{pk_d}$, and $\mathsf{ak}^{\mathbb{P}}$
  cannot be $\mathcal{O}_{\mathbb{P}}$.
* The primary input is encoded as the following sequence of type
  $\mathbb{F}_{q_{\mathbb{P}}}^{[6]}$:
  $\big[\, \mathsf{Select}_x(\mathsf{g_d}), \mathsf{Select}_y(\mathsf{g_d}), \mathsf{Select}_x(\mathsf{pk_d}), \mathsf{Select}_y(\mathsf{pk_d}), \mathsf{Select}_x(\mathsf{rk}), \mathsf{Select}_y(\mathsf{rk}) \,\big]$.
* The decomposition of $\mathsf{ivk}$ used for the scalar multiplication
  $[\mathsf{ivk}]\, \mathsf{g_d}$ MUST be canonical, as for the Action circuit.
* The base point of the variable-base scalar multiplication
  $[\mathsf{ivk}]\, \mathsf{g_d}$ MUST be constrained to equal the primary input
  $\mathsf{g_d}$. The Action circuit as deployed before NU6.2 did not enforce
  this for its own variable-base scalar multiplication [^cve-2026-54496]. An
  unconstrained base would let a prover choose its own base and satisfy
  Diversified address integrity for any $\mathsf{pk_d}$.

The proving system is Halo 2 [^protocol-halo2] instantiated with the Pallas
and Vesta curves [^protocol-pallasandvesta], as for the Action circuit. The
verifying key for each $\mathsf{version}$ is determined by the circuit
description of that version.

TODO: pin the circuit description, and a digest of the verifying key, for
version 1.

### Spend-authority signature encoding

The raw encoding of a spend-authority signature is

$\mathsf{version} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{rk})) \,\|\, \sigma \,\|\, \pi$

where $\sigma$ is the 64-byte encoding of a $\mathsf{SpendAuthSig^{Orchard}}$
signature [^protocol-concretespendauthsig] and $\pi$ is the $\ell_\pi$-byte
Halo 2 proof. The raw encoding is $97 + \ell_\pi$ bytes long.

The text prefix of a spend-authority signature is the string `ZOrchAddrSig:`
(see [Text encoding]). A parser of spend-authority signatures MUST reject the
prefix `ZOrchRecvSig:` of a receive-authority signature.

### Spend-authority message digest

Given $\mathsf{version}$, $coinType$, $\mathsf{addr}$, $\mathsf{rk}$, $\pi$,
and the message $msg$, let

$digest = \mathsf{BLAKE2b\text{-}256}(\texttt{“ZOrchAddrSig”} \,\|\, coinType,\; \mathsf{version} \,\|\, \mathsf{addr} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(\mathsf{rk})) \,\|\, \pi \,\|\, msg)$.

The personalization is the 12-byte ASCII string `ZOrchAddrSig` followed by the
4-byte $coinType$, for a total of 16 bytes. Since the length of $\pi$ is fixed
by $\mathsf{version}$, the input to the hash is unambiguous.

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
   secure source, and MUST NOT be accepted from the party that asks for the
   signature. With split signing, the signing device receives $\alpha$ from the
   proving device and performs the checks that are specified after these steps.
4. Let $\mathsf{rk} = \mathsf{SpendAuthSig^{Orchard}.RandomizePublic}(\alpha, \mathsf{ak}^{\mathbb{P}})$.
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
9. Let $\sigma = \mathsf{SpendAuthSig^{Orchard}.Sign}(\mathsf{rsk}, digest)$, where
   the signing algorithm uses $T'$ as its random byte sequence $T$
   [^protocol-concretespendauthsig].
10. Return $(1, \mathsf{rk}, \sigma, \pi)$.

Steps 8 and 9 hedge the signing nonce. $\mathsf{SpendAuthSig^{Orchard}.Sign}$
derives its nonce from random bytes, the validating key, and the message, but
not from the signing key. If the random bytes were predictable, a single
signature would reveal $\mathsf{rsk}$, and together with $\alpha$ it would
reveal $\mathsf{ask}$. Because $T'$ depends on $\mathsf{rsk}$, a party that does
not have the key cannot predict it, even when $T$ is predictable. The resulting
signature verifies in the same way as any other
$\mathsf{SpendAuthSig^{Orchard}}$ signature.

Steps 1 to 6 require only the full viewing key and $\alpha$. Steps 7 to 9
require $\mathsf{ask}$, $\alpha$, and $digest$. Implementations MAY perform the
two groups of steps on different devices. A signing device that receives
$\alpha$, $\mathsf{rk}$, and $\pi$ from another device:

* MUST have the full viewing key of its $\mathsf{ask}$, and MUST check that the
  address is derived from that full viewing key, as in step 2;
* MUST check that $\mathsf{rk} = \mathsf{SpendAuthSig^{Orchard}.RandomizePublic}(\alpha, \mathsf{ak}^{\mathbb{P}})$
  for its own $\mathsf{ak}^{\mathbb{P}}$;
* MUST compute $digest$ itself from the address, $\mathsf{rk}$, $\pi$, and $msg$;
* SHOULD show $msg$ and the address to the user before it signs.

The address check is necessary because the other device can create $\pi$ for a
related key
$\mathsf{ak}' = \mathsf{ak}^{\mathbb{P}} + [\delta]\, \mathcal{G}^{\mathsf{Orchard}}$
and supply the randomizer $\alpha + \delta$. In that case $\mathsf{rk}$ is
correct for the signing device's key, but the address belongs to $\mathsf{ak}'$.
Without the address check, the signing device would sign for an address that is
not its own.

A signing device MUST NOT offer an interface that signs an arbitrary 32-byte
value with $\mathsf{rsk}$. Such an interface could be used to authorize a
transaction.

### Spend-authority verification

The inputs to the verification algorithm are the address $\mathsf{addr}$,
$coinType$, the message $msg$, and the raw encoding of a spend-authority
signature. The verifier proceeds as follows, returning false if any step fails:

1. Parse the first byte as $\mathsf{version}$. If $\mathsf{version}$ is not a
   version that this ZIP defines for the spend-authority scheme, return false.
   If the length of the encoding is not $97 + \ell_\pi$ for that version, return
   false.
2. Parse $\mathsf{addr}$ as $(\mathsf{d}, \mathsf{pk_d})$. Let
   $\mathsf{pk_d} = \mathsf{abst}_{\mathbb{P}}$ of its 32-byte encoding. If
   this is $\bot$ or $\mathcal{O}_{\mathbb{P}}$, return false.
3. Let $\mathsf{rk} = \mathsf{abst}_{\mathbb{P}}$ of bytes 1 to 32 of the
   encoding. If this is $\bot$ or $\mathcal{O}_{\mathbb{P}}$, or if the
   encoding is not canonical, return false.
4. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.
5. Let $digest$ be computed as in [Spend-authority message digest].
6. If $\mathsf{SpendAuthSig^{Orchard}.Verify}(\mathsf{rk}, digest, \sigma) = 0$,
   return false.
7. Verify $\pi$ with the verifying key for $\mathsf{version}$ and primary input
   $(\mathsf{g_d}, \mathsf{pk_d}, \mathsf{rk})$. If verification fails, return
   false.
8. Return true.

Step 6 is cheaper than step 7, which allows a verifier to reject a damaged
signature at a low cost. This order does not protect against an attacker, who
can produce a valid $\sigma$ under its own $\mathsf{rk}$ together with an
invalid $\pi$, and the verifier then has to perform step 7. The result is
the same in either order.

## Receive-authority signatures

### Receive-authority parameters

Let $H^*(x) = \mathsf{LEOS2IP}_{512}(\mathsf{BLAKE2b\text{-}512}(\texttt{“ZcashRecvSigHash”}, x)) \bmod r_{\mathbb{P}}$.

### Receive-authority statement

A receive-authority signature for the address $(\mathsf{d}, \mathsf{pk_d})$
proves knowledge of a scalar $x ⦂ \{ 1 .. r_{\mathbb{P}}-1 \}$ such that

$\mathsf{pk_d} = [x]\, \mathsf{g_d}$ where $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.

For an address that was derived as the protocol specifies, this is the relation
between the address and its incoming viewing key
[^protocol-orchardkeycomponents]: $\mathsf{g_d}$ has order $r_{\mathbb{P}}$,
which makes $x$ unique, and $x = \mathsf{ivk} < q_{\mathbb{P}}$.

The signature does not prove that $x < q_{\mathbb{P}}$, and it does not prove
that $x$ is an output of $\mathsf{Commit^{ivk}}$. Any party can choose $x$,
construct the address $(\mathsf{d}, [x]\, \mathsf{g_d})$, and sign for it. This
does not weaken what a receive-authority signature proves, because the signer
can still decrypt notes that are sent to the address.

### Receive-authority signature encoding

The raw encoding of a receive-authority signature is the 65-byte string

$\mathsf{version} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(R)) \,\|\, \mathsf{I2LEOSP}_{256}(s)$.

The text prefix of a receive-authority signature is the string `ZOrchRecvSig:`
(see [Text encoding]). A parser of receive-authority signatures MUST reject the
prefix `ZOrchAddrSig:` of a spend-authority signature.

### Receive-authority message digest

Given $\mathsf{version}$, $coinType$, $\mathsf{addr}$, and the message $msg$,
let

$digest = \mathsf{BLAKE2b\text{-}256}(\texttt{“ZOrchRecvSig”} \,\|\, coinType,\; \mathsf{version} \,\|\, \mathsf{addr} \,\|\, msg)$.

The personalization is the 12-byte ASCII string `ZOrchRecvSig` followed by the
4-byte $coinType$, for a total of 16 bytes.

### Receive-authority signing

The inputs to the signing algorithm are an Orchard incoming viewing key
$\mathsf{ivk}$ for the scope (external or internal [^zip-0032]) that derives
the address, the address $(\mathsf{d}, \mathsf{pk_d})$, $coinType$, and the
message $msg$. A signer that has a full viewing key, a unified viewing key, or a
spending key MUST first derive $\mathsf{ivk}$ for the address's scope as
specified in § 4.2.3 ‘Orchard Key Components’ [^protocol-orchardkeycomponents].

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

Implementations MUST compute $[k]\, \mathsf{g_d}$ and $s$ in constant time
with respect to $k$ and $\mathsf{ivk}$.

### Receive-authority verification

The inputs to the verification algorithm are the address $\mathsf{addr}$,
$coinType$, the message $msg$, and the raw encoding of a receive-authority
signature. The verifier proceeds as follows, returning false if any step
fails:

1. If the encoding is not 65 bytes long, return false. Parse the first byte
   as $\mathsf{version}$. If it is not a version that this ZIP defines for the
   receive-authority scheme, return false.
2. Parse $\mathsf{addr}$ as $(\mathsf{d}, \mathsf{pk_d})$. Let
   $\mathsf{pk_d} = \mathsf{abst}_{\mathbb{P}}$ of its 32-byte encoding. If
   this is $\bot$ or $\mathcal{O}_{\mathbb{P}}$, return false.
3. Let $R = \mathsf{abst}_{\mathbb{P}}$ of bytes 1 to 32 of the encoding. If
   this is $\bot$ or $\mathcal{O}_{\mathbb{P}}$, or if the encoding is not
   canonical, return false.
4. Let $s = \mathsf{LEOS2IP}_{256}$ of bytes 33 to 64 of the encoding. If
   $s \geq r_{\mathbb{P}}$, return false.
5. Let $\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$.
6. Let $digest$ be computed as in [Receive-authority message digest], and let
   $c = H^*(\mathtt{0x01} \,\|\, \mathsf{LEBS2OSP}_{256}(\mathsf{repr}_{\mathbb{P}}(R)) \,\|\, \mathsf{addr} \,\|\, digest)$.
7. If $[s]\, \mathsf{g_d} = R + [c]\, \mathsf{pk_d}$, return true. Otherwise
   return false.

## Verifier requirements

A verifier MUST decide whether it requires spend authority or receive authority
before it parses a signature. An interface that verifies signatures MUST take
the required authority as an input, and MUST NOT accept a receive-authority
signature where spend authority is required. A verifier that requires proof of
spend authority or of control of funds MUST require a spend-authority signature.

A verifier that shows a successful result of [Spend-authority verification]
MUST describe it as proving control of spend authority for the Orchard Receiver.

A verifier that shows a successful result of [Receive-authority verification]
MUST describe it as proving that the signer can receive and view payments to
the Orchard Receiver. It MUST NOT describe it as proving ownership or control of
the address or of any funds.

In both cases the verifier MUST describe the result as applying to the Orchard
Receiver, and not to the whole Unified Address. An attacker can combine a
victim's Orchard Receiver with its own transparent or Sapling Receiver into a
new Unified Address, and a signature from the victim then verifies for that
Unified Address.

## Signer requirements

A wallet MUST sign only for an address that its user selected. It MUST NOT sign
for an address that a requester supplied without the approval of the user, and
it MUST NOT tell the requester that it cannot sign for such an address. If it
refuses, the refusal MUST NOT reveal the reason. Otherwise a requester could
send candidate addresses and learn which of them belong to one wallet, which
would defeat diversifier unlinkability in practice.

These requirements apply to both schemes. [Spend-authority signing] contains the
additional requirements for a signing device of the spend-authority scheme.

## Application requirements

A signature of either scheme does not provide freshness and is not bound to a
context (see [Non-requirements for both schemes]). An application that requires
a signature for a single session or service, such as a sign-in, MUST include a
challenge from the verifier and the name of the service in $msg$.


# Rationale

## Rationale for two separate schemes

A single format with a flag that selects receive or spend authority would allow
a verifier that checks the flag incorrectly to accept a receive-authority
signature where it requires spend authority. With separate personalizations,
lengths, and text prefixes, a signature of one scheme cannot be parsed as a
signature of the other, and a downgrade is possible only if the verifier calls
the wrong function.

A spend-authority signature implies receive authority, because the spending key
derives $\mathsf{ivk}$. The reverse is not true.

## Rationale for signing only the Orchard Receiver

The schemes cannot prove any property of a transparent or Sapling Receiver. If
the signature were over the full Unified Address string, a reader could assume
that it applies to all of the Receivers. Signing only the Orchard Receiver keeps
the signed data consistent with what is proven.

## Rationale for the spend-authority scheme

### Rationale for a dedicated circuit

PR 1154 [^pr-1154] reuses the Action circuit with a synthetic note, which
requires no new circuit code. However, the Action statement includes a 32-level
Merkle path, two note commitments, a nullifier, and a value commitment, and an
address signature does not use any of them. A single-Action Orchard proof is
4,992 bytes in the current `orchard` crate [^orchard-crate], which is a lower
bound on the size of such a signature, and the cited draft estimates about 5,120
bytes per signature.

The dedicated circuit keeps the two conditions that relate the spend key to the
address and removes everything else. Halo 2 does not require a per-circuit
trusted setup, which means that a new circuit requires only a library release
and a verifying key, without a parameter ceremony. A separate verifying key also
prevents an address signature proof from being confused with a transaction
proof.

The size of a Halo 2 IPA proof depends more on the number of columns and
polynomial openings than on the number of rows, and removing most of the rows
therefore reduces the size less than proportionally. When the same conditions
are implemented with the Action circuit's own gadgets, which use ten advice
columns and two lookup arguments, the proof is 4,224 bytes. For this reason the
prototype of the circuit (see [Reference implementation]) arranges the same
constraint equations in three advice columns and one lookup argument, with more
rows, and its proof is 2,784 bytes.

This layout is new circuit code, and it has not been audited as the Action
circuit's gadgets have (see [Reference implementation]).

ZIP 304 [^zip-0304] reuses the Sapling Spend circuit with a fake note in a
one-leaf tree. As a result, all of its signatures for one address have the same
nullifier, and a party can link them without knowing the address. The dedicated
circuit does not have a nullifier, which avoids this problem.

### Rationale for computing g_d outside the circuit

Because $\mathsf{d}$ is public, computing
$\mathsf{g_d} = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$ does not require
zero knowledge. Computing it inside the circuit would require a hash-to-curve
gadget, which the Action circuit does not have.

### Rationale for the message outside the circuit

The RedPallas signature binds the message. Including the message in the circuit
would add a hash of arbitrary length to the statement without improving
security. The proof is bound to the message through $\mathsf{rk}$, and the
signature is bound to the proof because $\pi$ is part of $digest$.

### Rationale for including the proof in the digest

Halo 2 proofs are not guaranteed to be non-malleable. If $\pi$ were not part of
$digest$, an adversary could replace $\pi$ with a different valid proof for the
same primary input and produce a second valid encoding of the same signature.
ZIP 304 adds its proof to the digest for the same reason.

### Rationale for randomizing rk

Signing under $\mathsf{ak}^{\mathbb{P}}$ would publish $\mathsf{ak}$, which is
part of the full viewing key and is common to all diversified addresses of a
wallet, and every signature would then connect all addresses of that wallet. A
fresh $\alpha$ makes $\mathsf{rk}$ a uniformly random point, as it does for
transaction spends.

### Rationale for the ivk condition

The Diversified address integrity condition is taken unchanged from the
Action statement, including the case $\mathsf{ivk} = \bot$. Producing
$\mathsf{ivk} = \bot$ requires a Sinsemilla input whose hash is $\bot$, which
gives a nontrivial discrete logarithm relation between the Sinsemilla
generators [^protocol-sinsemillasecurity]. The case $\mathsf{ivk} = 0$ cannot
satisfy the condition, because $\mathsf{pk_d}$ cannot be
$\mathcal{O}_{\mathbb{P}}$. Keeping the condition identical allows this circuit
to use the constraint equations of the Action circuit's gadget, together with
the security analysis of those equations.

## Rationale for the receive-authority scheme

### Rationale for a Schnorr signature on base g_d

$\mathsf{pk_d} = [\mathsf{ivk}]\, \mathsf{g_d}$ is a discrete logarithm
relation with a public base and a public key, and a Schnorr signature proves
knowledge of $\mathsf{ivk}$ for such a relation without a circuit. The
spend-authority scheme requires a circuit because $\mathsf{ask}$ is related to
the address only through the $\mathsf{Commit^{ivk}}$ hash. RedPallas cannot be
reused unchanged because its base point is fixed, whereas here the base is
different for each address.

### Rationale for the hedged nonce of the receive-authority scheme

The nonce combines fresh randomness with $\mathsf{ivk}$ and $digest$. If the
random source fails and $T$ repeats, two signatures on the same digest are
identical, and signatures on different digests still use different nonces.
Neither case reveals $\mathsf{ivk}$. Purely random nonces would reveal
$\mathsf{ivk}$ after a single repetition across different messages.

### Rationale for the challenge input

The challenge covers $R$ and the full address, which binds both the base
$\mathsf{g_d}$ (through $\mathsf{d}$) and the public key $\mathsf{pk_d}$. This
prevents a signature for one address from being reinterpreted for another
address with a related base or key.

### Rationale for omitting outgoing viewing keys

The Orchard outgoing viewing key is a symmetric key that has no public
counterpart in the address. A verifier would not have a public value against
which to verify a signature for it, unless a zero-knowledge proof showed that it
derives from the same full viewing key as the address, and that would require a
BLAKE2b-based PRF in a circuit. Per-transaction outgoing visibility can already
be proven with ZIP 311 [^zip-0311].

## Security analysis

The two schemes are analyzed separately, and each analysis has its own
assumptions: A1 to A5 for the spend-authority scheme, and B1 to B3 for the
receive-authority scheme. This ZIP does not analyze a wallet that uses both
schemes with keys derived from one spending key (see [Open issues]).

### Security analysis of the spend-authority scheme

The scheme relies on the following assumptions, all of which Orchard already
relies on:

* A1. Knowledge soundness of Halo 2 in the random oracle model.
* A2. Zero knowledge of Halo 2.
* A3. Strong unforgeability of RedPallas under re-randomized keys, with a signing
  oracle that takes a message and a randomizer that the adversary chooses. This
  is the security requirement that the protocol specification puts on
  $\mathsf{SpendAuthSig^{Orchard}}$ [^protocol-abstractsigrerand]. It is required
  here both for the key $\mathsf{ak}^{\mathbb{P}}$ and for its negation, because
  the statement determines the key only up to sign. The author is not aware of a
  proof that RedPallas has this property (see [Open issues]).
* A4. Binding of $\mathsf{Commit^{ivk}}$ [^protocol-concretesinsemillacommit].
* A5. Collision resistance of BLAKE2b-256.

**Unforgeability.** Suppose an adversary outputs a valid signature
$(1, \mathsf{rk}^*, \sigma^*, \pi^*)$ on $msg^*$ for an honest address
$(\mathsf{d}, \mathsf{pk_d})$ that the signer did not sign.

1. By A1, an extractor recovers an auxiliary input
   $(\mathsf{ak}^*, \alpha^*, \mathsf{nk}^*, \mathsf{rivk}^*)$ satisfying the
   statement.
2. Diversified address integrity gives $[\mathsf{ivk}^*]\, \mathsf{g_d} = \mathsf{pk_d} = [\mathsf{ivk}]\, \mathsf{g_d}$,
   or $\mathsf{ivk}^* = \bot$, which is excluded by the Sinsemilla security
   argument. Since $\mathsf{g_d}$ has prime order $r_{\mathbb{P}}$ and both scalars
   are less than $q_{\mathbb{P}} < r_{\mathbb{P}}$, $\mathsf{ivk}^* = \mathsf{ivk}$.
3. By A4, $(\mathsf{Extract}_{\mathbb{P}}(\mathsf{ak}^*), \mathsf{nk}^*, \mathsf{rivk}^*)$
   equals the honest key's values, which gives $\mathsf{ak}^* = \pm \mathsf{ak}^{\mathbb{P}}$.
4. Spend authority gives $\mathsf{rk}^* = \mathsf{ak}^* + [\alpha^*]\, \mathcal{G}^{\mathsf{Orchard}}$
   with $\alpha^*$ known to the reduction.
5. $\sigma^*$ is a RedPallas signature under a known re-randomization of
   $\pm \mathsf{ak}^{\mathbb{P}}$ on a digest that the honest signer did not sign:
   a change to $msg$, $\mathsf{addr}$, $\mathsf{rk}$, or $\pi$ changes $digest$
   by A5. This remains true when the adversary chose $\alpha$ or produced $\pi$,
   because the argument uses the collision resistance of the digest and not the
   freshness of $\alpha$. This breaks A3.

The reduction answers the adversary's signing queries without $\mathsf{ask}$.
It samples $\alpha$, computes $\mathsf{rk}$, simulates $\pi$ by A2, and asks the
signing oracle of A3 for a signature on $digest$ with the randomizer $\alpha$.
The oracle of A3 must therefore accept randomizers, and the forgery in step 5
uses a randomizer $\alpha^*$ that the adversary chose. Unforgeability under a
single fixed key is not sufficient.

This argument is incomplete. Three points remain open (see [Open issues]):

* Step 1 uses knowledge soundness. The adversary also sees honest proofs for the
  same key, which means that the argument requires simulation extractability of
  Halo 2. The author is not aware of a proof of that property. Including $\pi$
  in $digest$ helps, but it does not replace the property.
* In the case $\mathsf{ak}^* = -\mathsf{ak}^{\mathbb{P}}$, the forgery is under
  $-\mathsf{ak}^{\mathbb{P}} + [\alpha^*]\, \mathcal{G}^{\mathsf{Orchard}}$. This
  is not a re-randomization of $\mathsf{ak}^{\mathbb{P}}$, and a signature cannot
  be negated into one, because the challenge covers $\mathsf{rk}$. This case
  requires a separate argument.
* With split signing, the adversary can be the proving device, in which case it
  chooses $\alpha$ and the address. The argument then relies on the checks that
  the signing device performs in [Spend-authority signing].

The argument shows why both parts are necessary. A party with the full viewing
key knows $(\mathsf{ak}, \mathsf{nk}, \mathsf{rivk})$ and can produce $\pi$ for
any $\mathsf{rk}$ that it chooses, but step 5 still requires $\mathsf{ask}$. A
party with only the incoming viewing key cannot produce $\pi$, because step 3
requires an opening of $\mathsf{ivk}$ under $\mathsf{Commit^{ivk}}$.

**Non-malleability.** $digest$ covers $\mathsf{version}$, $coinType$,
$\mathsf{addr}$, $\mathsf{rk}$, $\pi$, and $msg$. Changing any of them changes
$digest$ by A5 and reduces to unforgeability. Changing only $\sigma$ for the
same $digest$ requires breaking the strong unforgeability of RedPallas.

**Key privacy and unlinkability.** By A2, $\pi$ can be simulated from the
primary input. With $\alpha$ uniform, $\mathsf{rk}$ is a uniform point
independent of $\mathsf{ak}^{\mathbb{P}}$, and $\sigma$ is a Schnorr signature
under $\mathsf{rk}$ that can be simulated in the random oracle model. The whole
signature can therefore be simulated from $(\mathsf{addr}, msg)$. Diversifier
unlinkability follows from this and from the unlinkability of Orchard
diversified addresses.

**Domain separation.** Transaction spend authorization signs a ZIP 244
[^zip-0244] signature digest computed with different BLAKE2b personalizations.
A collision between the two would contradict A5. $\mathsf{version}$ and
$coinType$ in the digest prevent replay across versions and networks. Because
the verifying key is different from that of the Action circuit, a proof for one
circuit does not verify under the key of the other circuit.

### Security analysis of the receive-authority scheme

The scheme relies on these assumptions:

* B1. The discrete logarithm problem is hard on Pallas.
* B2. $H^*$ and $\mathsf{DiversifyHash^{Orchard}}$ behave as random oracles,
  into scalars and into the group respectively.
* B3. BLAKE2b-256 is collision resistant.

**Unforgeability.** Given a discrete logarithm challenge $(G, Y = [x]\, G)$,
a reduction simulates a wallet with $\mathsf{ivk} = x$. It programs
$\mathsf{DiversifyHash^{Orchard}}$ to map each queried $\mathsf{d}$ to
$\mathsf{g_d} = [\rho_\mathsf{d}]\, G$ for a random $\rho_\mathsf{d}$, which
gives $\mathsf{pk_d} = [\rho_\mathsf{d}]\, Y = [x]\, \mathsf{g_d}$ for every
address. It answers signing queries without $x$ by choosing random $c$ and $s$,
setting $R = [s]\, \mathsf{g_d} - [c]\, \mathsf{pk_d}$, and programming $H^*$
to return $c$. By the forking lemma, a forger gives two accepted signatures
with the same $R$ and different challenges, from which
$x = (s - s') / (c - c') \bmod r_{\mathbb{P}}$. This contradicts B1. It also
shows that signatures for other diversified addresses of the same key do not help
to forge a signature for a new address.

**Non-malleability.** $digest$ covers $\mathsf{version}$, $coinType$,
$\mathsf{addr}$, and $msg$, and the challenge covers $R$ and $\mathsf{addr}$.
Changing any of them changes $c$ by B2 and B3 and reduces to unforgeability.
Because verifiers accept only canonical $R$ and $s < r_{\mathbb{P}}$, each
signature has one encoding. A second valid $s$ for the same $R$ and $c$ would
reveal $\mathsf{ivk}$.

**Key privacy and unlinkability.** The simulation above produces signatures
from only $(\mathsf{addr}, msg)$, which shows that a signature does not reveal
$\mathsf{ivk}$. Diversifier unlinkability follows from this and from the
unlinkability of Orchard diversified addresses.

**Domain separation.** The digest personalization `ZOrchRecvSig` differs from
the spend-authority scheme's `ZOrchAddrSig` and from the ZIP 244 [^zip-0244]
personalizations. $H^*$ uses `ZcashRecvSigHash`, which differs from the
RedPallas hash personalization [^protocol-concretereddsa]. The two address
signature schemes also differ in encoded length.

**Reuse of ivk for key agreement.** $\mathsf{ivk}$ is also the
$\mathsf{KA^{Orchard}}$ private key used for note decryption
[^protocol-concreteorchardkeyagreement]. Signatures do not weaken key
agreement, because they can be simulated without $\mathsf{ivk}$.

The other direction has not been proven. The unforgeability reduction above sets
$\mathsf{ivk} = x$ and cannot answer the key agreement of the wallet, which is
the decryption of notes with an ephemeral key that the adversary chose. A
complete reduction requires a Diffie-Hellman oracle, which makes the assumption
a gap discrete logarithm assumption instead of B1. The known results on the
joint security of Diffie-Hellman key agreement and Schnorr signatures use a
fixed generator, and they do not apply to a base that changes with the address.

The author is not aware of an attack. Orchard does not give an adversary a
Diffie-Hellman oracle for $\mathsf{ivk}$, because the shared secret is an input
to a key derivation function. This scheme does not add such an oracle either:
the signer refuses an address that its key does not derive, which fixes the base
to $\mathsf{DiversifyHash^{Orchard}}(\mathsf{d})$ in every signature. The
joint-security argument remains open and requires independent review.

## Use with ZIP 311

ZIP 311 [^zip-0311] defines an optional address proof for spends in a payment
disclosure. An Orchard version can prove the Action statement for the spent
note and the Address signature statement with the same $\alpha$. Both proofs
then have the same $\mathsf{rk}$, and one RedPallas signature under
$\mathsf{rk}$ covers the disclosure. Equal $\mathsf{rk}$ values show that one
party controls both keys. They do not show that the keys are equal, which is
consistent with ZIP 311's definition of the sender as the party that controls
spend authority. They also do not show that the spent note was at the address,
or at an address of the same wallet. A disclosure that requires that connection
has to prove it separately.


# Reference implementation

TBD. The upstream `orchard` crate does not contain an implementation of either
scheme.

A prototype of both schemes exists outside the upstream repositories. It is not
a reference implementation, but the sizes in this ZIP were measured on it, and
an upstream implementation is expected to reproduce it.

The prototype of the Address signature circuit does not use the gadget
implementations of the Action circuit. It has its own chip, with 15 gates and
one lookup argument in three advice columns:

* Each gate has the polynomial constraints of the corresponding gate of
  `halo2_gadgets` 0.5.0 or of the Orchard `Commit^ivk` chip, with the cells in
  different positions.
* Range checks use the Sinsemilla generator table through the lookup argument of
  the Sinsemilla gate, whereas the Action circuit uses a second lookup argument.
* The incomplete additions of the variable-base scalar multiplication form a
  single chain instead of the two parallel halves of the Action circuit.
* The base of the variable-base scalar multiplication is constrained to equal the
  primary input $\mathsf{g_d}$, as the anchored-base circuit version of
  `halo2_gadgets` 0.5.0 does.

This chip is new constraint code that has not been independently audited. The
evidence for its correctness consists of tests that compare it with the same
statement implemented with the audited gadgets, and tests that modify each
witnessed cell.

TBD: a machine-checked proof that the gates, the lookup, and the copy constraints
imply the Address signature statement, with the gate polynomials connected to the
pinned circuit description.

A version 1 proof is 2,784 bytes, and the raw encoding of a spend-authority
signature is 2,881 bytes. The raw encoding of a receive-authority signature is 65
bytes.


# Open issues

Issues for both schemes:

* Specify how a signing device shows $msg$, including the character encoding, a
  length limit, and the treatment of control characters. Without such a rule, a
  wallet can show text that differs from the text that a verifier reads.
* Analyze a wallet that uses both schemes with keys derived from one spending
  key. The analyses in [Security analysis] consider each scheme separately.
* Add test vectors.
* Implement both schemes in the upstream `orchard` crate (see
  [Reference implementation]).

Issues for the spend-authority scheme:

* Prove, or find a proof, that RedPallas is strongly unforgeable under
  re-randomized keys with adversary-chosen randomizers (assumption A3).
* Complete the unforgeability argument (see
  [Security analysis of the spend-authority scheme]).
* Specify signing with FROST [^zip-0312]. ZIP 312 derives the randomizer from the
  signing package, but here the message of the package, $digest$, depends on
  the randomizer through $\mathsf{rk}$ and $\pi$. Each participant must also be
  able to check what it signs. Version 1 does not specify FROST.
* Pin the circuit description and a digest of the verifying key for version 1 in
  this ZIP, and require an implementation to check the digest of the key that it
  builds. The prototype checks the pin only in a test.
* Obtain an independent audit of the circuit.
* Write a machine-checked proof that the constraints of the circuit imply the
  Address signature statement.

Issues for the receive-authority scheme:

* Write the joint-security argument for $\mathsf{ivk}$ as a key agreement key and
  a signing key, under a gap discrete logarithm assumption, and obtain an
  independent review of it.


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

[^protocol-halo2]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.4.10.3: Halo 2](protocol/protocol.pdf#halo2)

[^protocol-orchardpaymentaddrencoding]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0244]: [ZIP 244: Transaction Identifier Non-Malleability](zip-0244.rst)

[^zip-0304]: [ZIP 304: Sapling Address Signatures](zip-0304.rst)

[^zip-0311]: [ZIP 311: Zcash Payment Disclosures](zip-0311.rst)

[^zip-0312]: [ZIP 312: FROST for Spend Authorization Multisignatures](zip-0312.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^slip-0044]: [SLIP-0044: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

[^RFC4648]: [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)

[^pr-1154]: [zcash/zips pull request 1154 (closed): Orchard Address Signatures (draft)](https://github.com/zcash/zips/pull/1154)

[^orchard-crate]: [orchard 0.14.0, src/circuit.rs](https://docs.rs/crate/orchard/0.14.0/source/src/circuit.rs)

[^cve-2026-54496]: [CVE-2026-54496 (GHSA-ww9q-8r59-xv46): Missing copy constraint in halo2_gadgets variable-base scalar multiplication allows under-constrained base, breaking Orchard Action circuit soundness](https://github.com/advisories/GHSA-ww9q-8r59-xv46)
