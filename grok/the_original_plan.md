# Quantum-safe likes and matches

A [wave](#wave), a [withdraw](#withdraw), an [expiry](#expiry), a [match](#match), an [enrollment](#enrollment), and a [rotation](#rotation) are [leaves](#leaf). The [fold](#fold), the [grace](#grace), the [epoch](#epoch), the two copies, the [inclusion proof](#inclusion-proof), and the daily Bitcoin [anchor](#anchor) are the record. A changed byte fails the [hash](#hash), the stamp, or the inclusion proof, and the phone shows nothing. The sender still tells a drop because the screen says the wave went out only after the read-back, the [seal](#seal), and the other person's tree all agree. [Totals](#totals) count what the function committed, so a bug that shows nothing is a gap between that count and the phone.

This document replaces the cryptography. Ed25519 and `crypto_box_seal` come out. The smallest finished NIST algorithms go in. The leaf version is `v = 2`. A version-1 stamp does not verify here.

A first-reading rewrite of this plan is [beginner.md](beginner.md). The arithmetic is in [math.md](math.md).

## Vocabulary

<a id="admin-opening"></a>
### Admin opening

The [opening](#opening) fields stored on each person's [leaf](#leaf) copy, kept so a wiped [cache](#cache) can be rebuilt once while the [leaf](#leaf) still exists. They include `senderPub` and the 64-byte `leafHash`. They do not repeat the signature. They are deleted with the [leaf](#leaf). The parties can still open their [seals](#seal) with their seal keys until then.

<a id="anchor"></a>
### Anchor

The daily [OpenTimestamps](#opentimestamps) proof that commits a [head](#head)'s [Merkle root](#merkle-root) into a [Bitcoin transaction](#bitcoin-transaction). The phone checks that [transaction](#bitcoin-transaction) against the Bitcoin network. A [leaf](#leaf) the anchor does not cover is [pending](#pending).

<a id="bitcoin-transaction"></a>
### Bitcoin transaction

The [transaction](#bitcoin-transaction) [OpenTimestamps](#opentimestamps) uses to commit a [Merkle root](#merkle-root). The phone confirms it sits in a [block](#block) by asking the Bitcoin network for the [block header](#block). Firebase is not the source of that [header](#block).

<a id="block"></a>
### Block

A Bitcoin block. The [anchor](#anchor)'s [Bitcoin transaction](#bitcoin-transaction) has to be inside one. This design does not put each [wave](#wave) in its own block.

<a id="cache"></a>
### Cache

`likeList` and `matchList`. The Firestore copy of the [fold](#fold), so the inbox can load without walking the [log](#log). If the cache and the [leaves](#leaf) disagree, the screen follows the [leaves](#leaf).

<a id="chain"></a>
### Chain

A public blockchain. Events are not written to one. Once a day the [anchor](#anchor) commits the [head](#head) into Bitcoin, and the phone checks that [witness](#witness) there.

<a id="consistency-proof"></a>
### Consistency proof

The proof that a later [head](#head) in the same [epoch](#epoch) is the earlier [head](#head) plus new [leaves](#leaf) only. It compares two [heads](#head) the phone was handed. It does not prove those [heads](#head) are the ones Bitcoin has. A new [epoch](#epoch) does not carry this proof. Its [head](#head) names the previous [anchored](#anchor) [root](#merkle-root) instead.

<a id="device-key"></a>
### Device key

Two pairs generated on the phone. The sign key is ML-DSA-44. Its private half is the 32-byte seed FIPS 204 expands, and its public half is 1,312 bytes. The seal key is ML-KEM-512. Its private half is the 64-byte seed pair FIPS 203 expands (`d` and `z`), and its public half is 800 bytes. The server never gets either private half. Android and iOS do not keep these algorithms in the hardware keystore, so each seed is wrapped by a non-exportable platform key. Both public halves are [enrolled](#enrollment) in one [leaf](#leaf). A [wave](#wave) counts only when the stamp matches the enrolled sign key already in the [log](#log). A [seal](#seal) opens only with the seal private half it was closed to.

<a id="enrollment"></a>
### Enrollment

Writing both public halves into a [leaf](#leaf) stamped by the sign key. A later key is a [rotation](#rotation). A [public key](#device-key) read from the user document is not enrollment.

<a id="epoch"></a>
### Epoch

The trees of [leaves](#leaf) still inside their [grace](#grace), one tree per person, under one [head](#head). Inside an epoch each person's tree only grows. When a [grace](#grace) ends, those [leaves](#leaf) are deleted and the next [head](#head) starts a new epoch. The new tree for each person is the surviving [leaves](#leaf), with the same bytes, and its [head](#head) names the last [anchored](#anchor) [root](#merkle-root). A [leaf](#leaf) whose [grace](#grace) has ended may be absent. A [leaf](#leaf) of theirs still inside its [grace](#grace) has to be present.

<a id="expiry"></a>
### Expiry

A server-signed [leaf](#leaf), `expire-like` or `expire-match`, that takes a [wave](#wave) or a [match](#match) out of the [fold](#fold) when the 24 hour timer is due. The [log key](#log-key) stamps it. The timer stays an inbox rule. It is not [log](#log) state.

<a id="fold"></a>
### Fold

What is live right now, derived only from the [leaves](#leaf). A [wave](#wave) is in the fold when its [leaf](#leaf) has no later [withdraw](#withdraw) or expire-like. A [match](#match) is in the fold when its [leaf](#leaf) has no later expire-match. The screen shows the fold.

<a id="grace"></a>
### Grace

48 hours after the last dependent has left the screen. A [match](#match) keeps the two [wave](#wave) [leaves](#leaf) it names. The refreshed like timer keeps them again. The expire-like [leaf](#leaf) is the last dependent in that chain. A [wave](#wave) also depends on the [enrollment](#enrollment) or [rotation](#rotation) [leaf](#leaf) that named its key, so that key [leaf](#leaf) stays through the [wave](#wave)'s grace. The longest case is about five days from the first [wave](#wave). After the grace the bytes are deleted, and a check is no longer possible.

<a id="hash"></a>
### Hash

A SHA-512 digest. A [leaf](#leaf) hash is `SHA-512(0x00 || leaf bytes)`. An interior node is `SHA-512(0x01 || left || right)`. The [Merkle root](#merkle-root) is the hash of the whole tree. [OpenTimestamps](#opentimestamps) then carries that 64-byte root to Bitcoin with SHA-256.

<a id="head"></a>
### Head

The signed statement of the current [epoch](#epoch): how many events it holds, what its [Merkle root](#merkle-root) is, and which previous [anchored](#anchor) [root](#merkle-root) it names. Published every few minutes, or every hundred [leaves](#leaf), and again when a [grace](#grace) ends and a new [epoch](#epoch) starts. A head is not publication. Publication is an [anchor](#anchor). The [log key](#log-key) stamps it with ML-DSA-44.

<a id="hide"></a>
### Hide

The recipient suppressing a [wave](#wave) on their own phone. Stored on the device and at `users/{uid}/private/hidden/{eventId}`. A hide is not a [leaf](#leaf), and the sender is not told. The [cache](#cache) row stays until a real [withdraw](#withdraw) or [expiry](#expiry). Dismiss is this action.

<a id="inclusion-proof"></a>
### Inclusion proof

The short list of sibling [hashes](#hash) that shows one [leaf](#leaf) sits under a person's root, and that the person's root sits under the [head](#head). Each sibling is 64 bytes. The sender uses it to see that the other person's tree contains the [leaf](#leaf). The phone uses it to see that its own root sits under the [head](#head). The phone rebuilds its own root from its own [leaves](#leaf).

<a id="leaf"></a>
### Leaf

One event in the [log](#log). A [wave](#wave), a [withdraw](#withdraw), an [expiry](#expiry), a [match](#match), a key [enrollment](#enrollment), or a [rotation](#rotation). A [leaf](#leaf) is not edited. It is deleted only when its [grace](#grace) has ended. Until then a later event points back at an earlier [leaf](#leaf), and that earlier [leaf](#leaf) is still there. The leaf version is `v = 2`.

<a id="leaf-list"></a>
### Leaf list

This person's [leaves](#leaf) still in the [epoch](#epoch), the documents at `users/{uid}/leaves`. The phone reads those documents and no one else's. It rebuilds its [Merkle root](#merkle-root) from the [hashes](#hash) and keeps them when an [inclusion proof](#inclusion-proof) shows that root under the [head](#head)'s [root](#merkle-root). A [leaf](#leaf) between two other people is not part of this read.

<a id="log"></a>
### Log

The events still inside their [grace](#grace). Each person's copy lives at `users/{uid}/leaves/{eventId}`. While a [leaf](#leaf) is there, this is the record of what happened for that person. The phone reads its own copies. It checks that its tree sits under the [head](#head), and it checks the [head](#head) against Bitcoin.

<a id="log-key"></a>
### Log key

The Cloud KMS key that signs [heads](#head) and server events, [expiry](#expiry) and [match](#match). Algorithm `PQ_SIGN_ML_DSA_44`, protection level software. The public half is [pinned](#pin) in the app. A [head](#head) signed by any other key is ignored. The [operator](#operator) holds this key, so the [pin](#pin) does not stop him from signing a second [log](#log). It does not sign a user's [wave](#wave).

<a id="man-in-the-middle"></a>
### Man in the middle

Anyone who can answer a phone's read or change a request. That includes a network attacker and the [operator](#operator). Each note on the sequence diagram is one of these places.

<a id="match"></a>
### Match

Two reciprocal live [waves](#wave). One [leaf](#leaf) names both [wave](#wave) event ids. The [log key](#log-key) stamps it. The device sign key does not. It stays in the [fold](#fold) until an expire-match [leaf](#leaf).

<a id="merkle-root"></a>
### Merkle root

The single [hash](#hash) at the top of the current [epoch](#epoch). Each person has a root over their own [leaf](#leaf) [hashes](#hash). The [head](#head)'s [root](#merkle-root) is the root of those person roots. It is 64 bytes. Two [epochs](#epoch) with different [leaves](#leaf) have different roots. The [anchor](#anchor) commits that root into a [Bitcoin transaction](#bitcoin-transaction) through SHA-256 steps. The [head](#head) also names the previous [anchored](#anchor) [root](#merkle-root).

<a id="opening"></a>
### Opening

The plaintext inside a [seal](#seal). Kind, event id, ref, seq, at, exp, and peer. The recipient's seal also holds the sender's sign public key. The sender's seal does not, because the sender already holds that key. Names and photos stay on the [cache](#cache) row. They are not part of the [leaf](#leaf).

<a id="opentimestamps"></a>
### OpenTimestamps

The proof format of the daily [anchor](#anchor). A sequence of SHA-256 steps from the 64-byte [Merkle root](#merkle-root) to a [Bitcoin transaction](#bitcoin-transaction). The phone recomputes those steps itself. The tree underneath that root is SHA-512.

<a id="operator"></a>
### Operator

The holder of the [log key](#log-key) and the Cloud Functions. He can sign a second [head](#head) and write Firestore. He cannot stamp a user's [wave](#wave), and he cannot make a fake [Merkle root](#merkle-root) match Bitcoin. A new [epoch](#epoch) that drops a [leaf](#leaf) still inside its [grace](#grace) fails the phone that stored that [leaf](#leaf)'s [hash](#hash). A sender's [inclusion proof](#inclusion-proof) fails when the other person's tree omits that [leaf](#leaf).

<a id="pending"></a>
### Pending

A [leaf](#leaf) the phone has seen under a signed [head](#head), but that an [anchor](#anchor) this phone has confirmed does not cover yet. Pending [leaves](#leaf) stay off the settled inbox. If the later [anchor](#anchor) omits them, they come off the screen.

<a id="pin"></a>
### Pin

The [log key](#log-key)'s public half, 1,312 bytes, baked into the app binary. The phone rejects a [head](#head) signed by any other key, including a key served from Firestore.

<a id="pointer"></a>
### Pointer

The person's own [leaf](#leaf) copy at `users/{uid}/leaves/{eventId}`. A new document there wakes that phone. The document is the event. The phone checks it before it shows anything.

<a id="receipt"></a>
### Receipt

The [opening](#opening) fields on that person's [leaf](#leaf) copy, kept so a reinstall can fetch them during the [grace](#grace). The phone stores the same fields in SQLite only after the [leaf](#leaf) checks out. The server can write those fields on its own, so they are never shown by themselves.

<a id="rotation"></a>
### Rotation

The user replacing their [device key](#device-key). The phone generates a new sign pair and a new seal pair, and the previous sign private half stamps a `rotate` [leaf](#leaf) whose payload is both new public halves. The function accepts at most three `rotate` [leaves](#leaf) for that account in a UTC day. The fourth request writes nothing. The first [enrollment](#enrollment) on an account is not a rotation and does not count. Old [waves](#wave) still name the sign key that stamped them. Seals closed to a retired seal public half open only with that private seed, so the phone keeps every prior seed. The previous key [leaf](#leaf) stays through this rotation's [grace](#grace), and through the [grace](#grace) of each [wave](#wave) that key signed.

<a id="scan-key"></a>
### Scan key

32 random bytes in `users/{uid}/private/log`, known to the phone and the functions. The functions use it to build a [tag](#tag) for the other person.

<a id="seal"></a>
### Seal

The ciphertext in a [leaf](#leaf), closed to one person's seal key. It is an ML-KEM-512 ciphertext, 768 bytes, plus AES-256-GCM of the [opening](#opening) under the shared secret. The shared secret is used once, so the nonce is twelve zero bytes and is not stored. The GCM tag is 16 bytes. User ids are not in the [leaf](#leaf) bytes. The two people in the event can open their seals.

<a id="seq"></a>
### Seq

The [leaf](#leaf)'s position in the [log](#log), a counting number. It only grows, so a [seq](#seq) is never reused. Both copies of an event carry the same [seq](#seq). The document id of a copy is the event id.

<a id="tag"></a>
### Tag

The first 8 bytes of an HMAC-SHA256 of the event id under the [scan key](#scan-key), stored on the [leaf](#leaf). The phone recognizes its own [leaves](#leaf) with this. A reader without the [scan key](#scan-key) cannot tell whose tag it is.

<a id="transaction"></a>
### Transaction

One Firestore commit. Both copies of the [leaf](#leaf) and the [cache](#cache) update land together, or not at all. When the event is a like or a [match](#match), the `appended` count on [totals](#totals) lands in that same commit. The copy is created, so a second write of the same event id fails while the first copy exists.

<a id="totals"></a>
### Totals

`users/{uid}/counters/logTotals`. The function's count of what it did for this account. `appended` counts likes this person sent and matches this person was part of. It moves only when both [leaf](#leaf) copies commit. A [withdraw](#withdraw) or an [expiry](#expiry) leaves it where it is. `refused` counts calls turned away before a [leaf](#leaf), one count per reason. `closed` counts likes and matches whose copies were deleted at the end of [grace](#grace). The phone keeps a separate tally of what it settled, what is still [pending](#pending), and what it rejected. The screen follows the [fold](#fold). A mismatch is an alarm. The document is not a [leaf](#leaf) and it is not under the [Merkle root](#merkle-root). The procedure is [the second check](#the-second-check).

<a id="wave"></a>
### Wave

A one-way like. A [leaf](#leaf) of kind `like`, plus a live [cache](#cache) row, until a [withdraw](#withdraw) or expire-like [leaf](#leaf).

<a id="withdraw"></a>
### Withdraw

The sender taking a [wave](#wave) back. A new [leaf](#leaf). The original [wave](#wave) [leaf](#leaf) stays through the [grace](#grace). The [cache](#cache) row is removed in that same [transaction](#transaction).

<a id="witness"></a>
### Witness

The copy of a [head](#head) that lives outside the project. Here that copy is the Bitcoin [anchor](#anchor).

## What a quantum computer changes

Shor's algorithm breaks Ed25519, X25519, and the secp256k1 signatures inside Bitcoin transactions. A signature from any of those curves can be forged once such a machine exists. The [device key](#device-key) stamp, the [seal](#seal), and a Bitcoin transaction signature are all in that set.

HMAC-SHA256 and AES-256 are not in that set. A 256-bit key stays past the 2^128 line after Grover's algorithm squares the work of a search.

SHA-256 is not. Grover brings a SHA-256 collision down to about 2^85 tries, under that line. The tree of [leaves](#leaf) is where that matters: a collision is a second history with the same [root](#merkle-root), and the Bitcoin stamp would still match. This plan hashes that tree with SHA-512. A SHA-512 collision is about 2^171 tries.

Bitcoin still stamps with SHA-256. The phone gives [OpenTimestamps](#opentimestamps) the 64-byte SHA-512 root. The proof from that root to the [Bitcoin transaction](#bitcoin-transaction) is SHA-256 steps, and the phone recomputes them. A different tree has a different SHA-512 root, so those steps do not land on the transaction in the [block](#block). Grover does not make a buried block cheap to replace. The phone checks that the transaction is in a block, and that the work in the headers is the chain it already accepted. It does not ask those headers to carry an unforgeable secp256k1 signature.

## The algorithms

Two algorithms, the smallest parameter set NIST has finished for each job.

| Job | Algorithm | Standard | NIST category | Public key | Ciphertext or signature |
| --- | --- | --- | --- | --- | --- |
| Stamp a wave, a withdraw, a rotation, a head, a match, an expiry | ML-DSA-44 | FIPS 204 | 2 | 1,312 | 2,420 |
| Seal an opening | ML-KEM-512 | FIPS 203 | 1 | 800 | 768 |

ML-DSA-44 is category 2 when the random source has 192 bits. The phone uses the platform generator. There is no smaller ML-DSA set. ML-KEM-512 is the smallest ML-KEM ciphertext. FIPS 203 names ML-KEM-768 as the default. Stepping up adds 320 bytes to each seal. The opening is deleted with the leaf, inside about five days, so the smaller set is the one this plan uses.

The seal is ML-KEM-512 plus AES-256-GCM. The 32-byte shared secret is the AES key. Each encapsulation is a new key, used once, so the nonce is twelve zero bytes and is not stored. The GCM tag is 16 bytes. A wrong private key fails the open, and the phone shows nothing.

The [scan key](#scan-key) stays 32 random bytes and HMAC-SHA256. The tree [hash](#hash) is SHA-512. A leaf hash is prefixed with `0x00` and an interior node with `0x01`. A [leaf](#leaf) hash is `SHA-512(0x00 || leaf bytes)`. An interior node is `SHA-512(0x01 || left || right)`. The [head](#head)'s [root](#merkle-root) hashes the person roots the same way, so that root is 64 bytes. An [inclusion proof](#inclusion-proof) carries 64-byte sibling hashes. `leafHash` on the copy is those 64 bytes.

Sizes this plan does not take:

| Choice | Why it loses |
| --- | --- |
| Ed25519 beside ML-DSA | A second stamp on every leaf. The curve stamp is the one Shor breaks. |
| SLH-DSA-SHA2-128s | 7,856-byte signatures. Cloud KMS offers it. A like leaf would carry that on every copy. |
| ML-DSA-65 and ML-KEM-768 | Signature 3,309, ciphertext 1,088, public key 1,952. About 3 KB more on a like copy. |
| FN-DSA (Falcon-512) | About 666-byte signatures and an 897-byte public key. NIST IR 8547, October 2026, still has FIPS 206 in development. Signing samples a Gaussian with floating point, and a biased sampler leaks the key while still producing valid signatures. A later revision can shrink the stamp if that standard ships with a phone implementation that does not leak. |
| LMS or XMSS | Smaller hash-based stamps, and a rolled-back counter forges the key. Phone backups roll state back. |

## Keys

Three jobs. The device job is two pairs, because a stamp and a seal are different algorithms.

**Device sign key.** ML-DSA-44, generated on the phone. The private half is the 32-byte seed FIPS 204 expands. The server never receives it. Android and iOS do not keep an ML-DSA key inside the hardware keystore, so the seed is wrapped by a non-exportable platform key. The public half is enrolled.

**Device seal key.** ML-KEM-512, generated beside the sign key. The private half is the 64-byte seed pair FIPS 203 expands (`d` and `z`). It is wrapped the same way. Seals addressed to a retired public half open only with that seed, so the phone keeps every prior seed. None of them leave the phone.

**Enrollment.** One [leaf](#leaf). The payload is both public halves. The sign key stamps that payload. Step 3 compares both halves to the ones this phone generated. A swapped sign key or a swapped seal key fails that read, and the phone refuses the account. A [public key](#device-key) read from the user document is still not enrollment.

**Rotation.** The previous sign key stamps a `rotate` leaf whose payload is the new sign public half and the new seal public half. The cap stays three rotations in a UTC day. The [operator](#operator) cannot sign one. Old waves still name the sign key that stamped them.

**Scan key.** 32 random bytes in `users/{uid}/private/log`, shared by the phone and the functions.

**Log key.** One Cloud KMS key, purpose `ASYMMETRIC_SIGN`, algorithm `PQ_SIGN_ML_DSA_44`, protection level software. The public half is [pinned](#pin) in the app. Heads, matches, and expiries are signed with it. Device waves are not. A head signed by any other key is ignored. The pin still does not stop the operator, who holds this key. Software protection is the same $0.06 a month key charge as the other plan. HSM protection is the expensive one.

When Cloud KMS will not take the raw leaf, the function signs with `PQ_SIGN_ML_DSA_44_EXTERNAL_MU`. The function computes μ as FIPS 204 section 6.2 specifies. The phone recomputes μ from the leaf bytes it read. A signature over a μ the phone did not compute is ignored.

The client signs a fixed string before the callable runs. The first line is `localizable-like-v2`.

```
localizable-like-v2
like
<eventId hex>
<peerUid>
<clientTime ms>
```

A [withdraw](#withdraw) signs the same way with `withdraw` and the original event id as the reference. [Enrollment](#enrollment) and [rotation](#rotation) stamp both public halves. A rotation is signed by the previous sign key:

```
localizable-like-v2
rotate
<eventId hex>
<new sign public key hex>
<new seal public key hex>
<clientTime ms>
```

The function rejects a stamp whose peer is not the callable argument, and rejects a `clientTime` more than a few minutes from the server clock.

## What goes in a leaf

The public bytes stay opaque. User ids stay out of them. The sign public key stays out of them, so stamps from one person do not cluster. Names and photos stay on the [cache](#cache) row.

| Field | Bytes | Where |
| --- | --- | --- |
| `v`, `kind`, `eventId` | 18 | Leaf, in the clear |
| `clientSig` or log signature | 2,420 | Leaf, once. Not copied into the seal or the admin opening |
| `senderTag`, `recipientTag` | 16 | Leaf |
| `sealForSender` | 873 | Leaf. Opening is kind, event id, ref, seq, at, exp, peer. 89 bytes plus the 768-byte KEM ciphertext and the 16-byte tag |
| `sealForRecipient` | 2,185 | Leaf. The sender opening plus the 1,312-byte sign public key |
| Admin opening | about 1,450 | This copy only. The repair fields, including `senderPub` and `leafHash`. The signature is read from the leaf |

The sender already holds their sign public key, so their seal does not carry it. The recipient's seal does, because the recipient checks the stamp under that key and then checks that key against the enrollment leaf in this [log](#log). A key that is only inside the seal does not count.

A like or withdraw copy is about 7 KB: the 5,512-byte leaf plus the admin opening. A match or an expiry is signed by the log key and names waves the phone already accepted, so those seals omit `senderPub`. That copy is about 4.5 KB.

An enrollment or a rotation is one copy, about 4.6 KB: both public halves and one 2,420-byte stamp, with no seals. The public halves have to be readable by a later verifier.

## Sequence

The arithmetic for each numbered step is in [math.md](math.md). That file repeats the formulas whenever they come back.

A [wave](#wave) and a [withdrawal](#withdraw), from key [enrollment](#enrollment) through the Bitcoin [anchor](#anchor) and the [grace](#grace) after the [wave](#wave) leaves the screen. A [match](#match) stretches that [grace](#grace). Each arrow is numbered. The note on an arrow is the [man in the middle](#man-in-the-middle) at that step. The same numbers are explained under the diagram.

The [pointer](#pointer) participant is named Inbox. The name Box is a sequence-diagram keyword, and using it stops the diagram from rendering.

```mermaid
sequenceDiagram
    participant Sender
    participant Fn as Function
    participant Log as likeLog
    participant Cache as likeList
    participant Inbox as leaves
    participant Recipient
    participant Chain as Bitcoin

    Sender->>Fn: 1. Enroll both device public keys
    Fn->>Log: 2. Append enrollment leaf
    Sender->>Log: 3. Read enrollment leaf
    Note over Sender,Log: MITM can store a different sign key or a different seal key. Sender refuses the account unless the leaf holds both keys this phone generated.

    Sender->>Sender: 4. Sign like, eventId, and peer
    Sender->>Fn: 5. giveLike
    Note right of Sender: MITM can change the peer or drop the call.<br/>The signature names the peer, so a swapped peer is rejected.<br/>A dropped call stays unsent.

    rect rgb(232, 240, 248)
        Note over Fn,Inbox: 6 to 8. One transaction, including the sender's appended total. The operator is the MITM on these writes.
        Fn->>Log: 6. Create the sender copy and the recipient copy
        Fn->>Cache: 7. Write row and sent expiry
        Fn->>Inbox: 8. The recipient copy wakes their phone
    end
    Note over Log,Inbox: Operator can skip a copy or write only the cache row. Neither is shown.

    Fn-->>Sender: 9. Return seq and leaf hash
    Note over Fn,Sender: MITM can return a hash for some other leaf.

    Sender->>Log: 10. Read this phone's copy
    Note over Sender,Log: MITM can return a fake leaf that matches the fake hash. The leaf stays pending until an anchored head covers it.

    Sender->>Sender: 11. Seal must name the signed peer

    Inbox-->>Recipient: 12. New leaf copy
    Note over Inbox,Recipient: MITM can signal an event the recipient never received.

    Fn-->>Recipient: 13. Data push with that event id
    Note over Fn,Recipient: MITM can add tray text or name an event with no leaf. The phone posts text only after the leaf check. A bad event shows nothing.

    Recipient->>Log: 14. Read this phone's copy
    Note over Recipient,Log: MITM can serve a fake leaf, or a sender key from the user doc. The stamp counts only under the enrolled sign key in this log. A key found only inside the seal does not count.

    alt leaf, signature, and peer check out
        Recipient->>Recipient: 15. Show the wave and post a local notice
    else check fails
        Recipient->>Recipient: 16. Show nothing
    end

    Recipient->>Cache: 17. readLikes
    Note over Recipient,Cache: MITM can put a wave in the cache that the log does not have. The cache is not drawn.

    Sender->>Fn: 18. withdrawLike for that event
    Note right of Sender: MITM can name a different event.<br/>The signature names the event, so the function rejects it.

    rect rgb(232, 240, 248)
        Note over Fn,Inbox: 19 to 21. One transaction.
        Fn->>Log: 19. Create both withdraw copies and keep the like copies through the grace
        Fn->>Cache: 20. Delete the row and the sent key
        Fn->>Inbox: 21. The recipient withdraw copy wakes their phone
    end
    Note over Log,Inbox: Operator can append a withdraw the sender never signed, or omit the recipient copy. An unsigned withdraw is not shown. A missing recipient copy fails the sender's inclusion proof.

    Inbox-->>Recipient: 22. New leaf copy
    Recipient->>Log: 23. Read the withdraw leaf
    alt sender signed this withdraw
        Recipient->>Recipient: 24. Tell them the wave was withdrawn
    else signature missing
        Recipient->>Recipient: 25. Show nothing
    end

    Recipient->>Log: 26. On open, read this phone's leaves and rebuild its root
    Note over Recipient,Log: MITM can omit a copy. The phone rebuilds its root from its own leaves. A root that is not under the head is rejected. The sender's proof fails when the other person's tree omits the leaf. A leaf whose grace has ended is already gone.

    Fn->>Chain: 27. Daily anchor of the head root
    Sender->>Fn: 28. Sender fetches head and timestamp proof
    Recipient->>Fn: 29. Recipient fetches head and timestamp proof
    Note right of Sender: MITM can serve a second history signed by the real log key,<br/>plus a fake timestamp proof.

    Sender->>Chain: 30. Sender confirms the transaction is in a block
    Recipient->>Chain: 31. Recipient confirms the transaction is in a block
    Note over Sender,Chain: MITM on the header source can bless a fake root. Headers come from the Bitcoin network, not from Firebase. The first anchor has no earlier root to name. After that, a head that does not name the last confirmed root, or that drops an in-grace leaf, is rejected.

    Note over Sender,Log: 32. The like leaf and the withdraw leaf stay 48 hours after the withdraw. That span is the grace.

    Fn->>Log: 33. When the grace ends, delete both copies of both leaves
    Note over Fn,Log: This delete is scheduled. A check of those leaves is no longer possible. Deleting a leaf that is still inside its grace is rejected at step 36.

    Fn->>Log: 34. Publish the next epoch head, naming the last anchored root and keeping every in-grace leaf of each person
    Fn->>Chain: 35. Daily anchor of the new epoch root
    Sender->>Chain: 36. Sender accepts the epoch when the head names the saved root and every in-grace hash is still there
    Recipient->>Chain: 37. Recipient accepts the same epoch
    Note over Sender,Chain: A tree that drops an in-grace leaf, or that names a different root, is rejected. A leaf whose grace has ended may be absent.
```

### 1. Enroll the device public keys

The sender phone generates two pairs at the same time. The sign key is ML-DSA-44. The seal key is ML-KEM-512. Each pair has one job.

The private halves stay on the phone, each wrapped by a non-exportable platform key. Step 1 does not enroll them, and the function never receives them. The sign private half stamps. A stamp is a signature: a proof that this phone, and no one else, approved a fixed string of bytes. The first stamp is the [enrollment](#enrollment) itself, which says both public halves in the [leaf](#leaf) belong to the phone holding this sign key. The same half later stamps each [wave](#wave) and each [withdraw](#withdraw). That is step 4. The seal private half opens a [seal](#seal). A [seal](#seal) closed to this phone opens only here.

The public halves are what this step sends. Publishing them does not let anyone stamp or open. Step 2 writes both into one [enrollment](#enrollment) [leaf](#leaf). When a later [leaf](#leaf) carries a stamp, the other phone tries that stamp against the enrolled sign public half. It matches, and the [wave](#wave) can count. It does not match, and the [wave](#wave) is dropped. The function closes each [seal](#seal) to the enrolled seal public half, and only the matching private half can open it.

This is the start of [enrollment](#enrollment). A [man in the middle](#man-in-the-middle) who answers this call can store a different sign key, a different seal key, or both, and later stamp [waves](#wave) as this person or open what was sealed to them. Nothing on the user document stops that. The check is step 3.

### 2. Append the enrollment leaf

The function writes a [leaf](#leaf) whose payload is both public halves, stamped by the sign key. The signed string starts with `localizable-like-v2` and names both halves. [Enrollment](#enrollment) is a [log](#log) event, not a field on the user document. A later [wave](#wave) is accepted only when it verifies under the sign key in this [leaf](#leaf). The [enrollment](#enrollment) [leaf](#leaf) stays through the [grace](#grace) of each [wave](#wave) and each [rotation](#rotation) that names it.

### 3. Read the enrollment leaf back

The sender reads their [enrollment](#enrollment) copy and checks that both keys inside it are the keys this phone just generated. If a [man in the middle](#man-in-the-middle) swapped either key at step 1, this read fails and the phone refuses the account. The sender does not trust the function's reply. The sender trusts the [leaf](#leaf) it can read.

### 4. Sign the wave

The phone draws an event id and signs a fixed string: `localizable-like-v2`, like, that event id, the peer id, and the phone's clock. The sign key does the signing. The function never sees the private half, so it cannot produce this stamp for a different peer.

### 5. Call giveLike

The phone sends the peer id, the event id, the time, and the stamp. A [man in the middle](#man-in-the-middle) can change the peer in the request. The function rejects the call when the signed peer and the argument differ. A changed stamp fails against the enrolled sign key. A dropped call stays unsent. The sender's screen does not say the [wave](#wave) went out.

Each rejection adds one to `refused.likes` on the sender's [totals](#totals). The reason is a bad stamp, not [enrolled](#enrollment), inbox full, a duplicate event id, or the usage cap. Those last two are inbox rules. They are not [log](#log) state. A dropped call never reaches the function, so `refused` stays still. The function writes the reason on the way out. The call still returns the error if that write fails.

### 6. Create both like copies

Inside one Firestore [transaction](#transaction) with steps 7 and 8, the function creates two copies of the `like` [leaf](#leaf) at the next [seq](#seq), one at `users/{sender}/leaves/{eventId}` and one at `users/{recipient}/leaves/{eventId}`. The [leaf](#leaf) bytes are the same on both: the client stamp, both [tags](#tag), and a [seal](#seal) for each person. The sender's [seal](#seal) does not carry the sign public key. The recipient's [seal](#seal) does. The [opening](#admin-opening) fields for that person sit on their copy. `create` fails if that event id is already there. The same [transaction](#transaction) adds one to `appended.likes` on the sender's [totals](#totals). The function adds one. It does not read the old number and write it back. The recipient's totals stay still for a like they received. A rolled-back transaction leaves the number where it was. The [operator](#operator) is the [man in the middle](#man-in-the-middle) here and can skip a copy. A skipped [leaf](#leaf) means there is no [wave](#wave), no matter what the [cache](#cache) says. The sender's [inclusion proof](#inclusion-proof) fails when the recipient's tree does not contain the [hash](#hash).

#### Q:
If the leaf is never appended, the sender should be able to see. What if the MITM sends a fake log?
#### A:
Step 3 sees a missing leaf when that read comes back empty or holds a different sign key or a different seal key. The phone refuses the account. A fake log hides the absence by answering the same read with a leaf that was never appended to the real log.
That fake leaf passes step 3 when it contains both keys this phone generated and this phone's stamp. The man in the middle already has all three from step 1. The ML-DSA check meets, because the stamp really was made by this phone's sign key. The sender's screen follows the leaf it was shown. Step 3 compares the keys to the keys this phone generated. It does not, by itself, prove which log the leaf was read from.
The leaf still has to sit under a head the phone will keep.
A network attacker stamps that head with a key of their own. The log public key is pinned in the app, so the phone rejects the head. Their fake log stops there.
The operator holds the real log key, so a second history stamped by him gets past the pin. He can also serve an OpenTimestamps proof he wrote himself. The phone recomputes that proof from the SHA-512 root through the SHA-256 steps down to a Bitcoin transaction id and asks the Bitcoin network whether that transaction is in a block. The fake log's Merkle root was never committed there. The proof fails. The phone drops the head, the enrollment leaf, and any copies that depended on them.
Until this phone has confirmed an anchor, the leaf stays pending and off the settled inbox. The real daily anchor commits a different root, and the fake enrollment is not in it. After one confirmed anchor, a second story that does not name that root, or that drops a leaf still inside its grace, is rejected.
The recipient runs the same Bitcoin check. A fake log shown to the sender and the real log shown to the recipient land on one root. The enrollment that existed only in the fake answer is gone.

### 7. Write the cache row

Same [transaction](#transaction). The recipient's `likeList` row and the sender's `sent` [expiry](#expiry) are the [cache](#cache) of this [leaf](#leaf). Writing the row without the [leaf](#leaf) is the split this design refuses. The phone does not draw a row that has no [leaf](#leaf).

### 8. The recipient copy wakes the phone

Same [transaction](#transaction). The recipient's copy is the [pointer](#pointer). It carries the event id, not a name and not a sentence. The [operator](#operator) can skip it. A copy is not shown until the [leaf](#leaf) checks out. A missing recipient copy fails the sender's [inclusion proof](#inclusion-proof). Step 26 is the recipient reading their own copies.

### 9. Return seq and leaf hash

The function tells the sender which [seq](#seq) was allocated and the SHA-512 [hash](#hash) of the [leaf](#leaf). A [man in the middle](#man-in-the-middle) can return the [hash](#hash) of some other [leaf](#leaf). The sender does not treat this reply as success. Success is step 10.

### 10. Read that leaf

The sender reads `users/{sender}/leaves/{eventId}` and recomputes the SHA-512 [hash](#hash). A [man in the middle](#man-in-the-middle) can serve a fake [leaf](#leaf) whose [hash](#hash) matches the fake reply from step 9. That pair is consistent with itself and still not the [log](#log) under the [head](#head). The [leaf](#leaf) stays [pending](#pending) until an [anchored](#anchor) [head](#head) covers its [seq](#seq). Steps 27 through 31 are that check. The sender also checks the [inclusion proof](#inclusion-proof) that the recipient's tree contains this [hash](#hash).

### 11. The seal must name the signed peer

The sender opens their [seal](#seal) with their seal private half and checks that the [opening](#opening) names the peer they signed at step 4. This is the retarget check on the way back. A [leaf](#leaf) that hashes correctly but names someone else is not this [wave](#wave). The sender's own screen does not say the [wave](#wave) was sent until this passes.

### 12. The recipient copy signals a new leaf

The recipient's listener on `users/{uid}/leaves` fires. This is the notification. The payload is the event id. A [man in the middle](#man-in-the-middle) can signal an event the recipient never received a real [leaf](#leaf) for. The phone does not show a [wave](#wave) from the signal. It reads the [leaf](#leaf) at step 14.

### 13. Data push with that event id

If the app process is dead, a data push carries the same event id so the phone wakes and runs the same handler. `announceLike` does not send "Someone waved at you". A [man in the middle](#man-in-the-middle) can add tray text or name an event with no [leaf](#leaf). The phone posts its own notice only after step 15. A bad event id produces no text.

### 14. Recipient reads their copy

The recipient reads `users/{recipient}/leaves/{eventId}`. The check is the SHA-512 [hash](#hash), the [seal](#seal) opening with this phone's seal key, and the sender stamp under the [enrolled](#enrollment) sign key, with this account as the signed peer. The sign public key comes out of the recipient's [seal](#seal), and it has to be the key in the [enrollment](#enrollment) [leaf](#leaf). A [man in the middle](#man-in-the-middle) can serve a fake [leaf](#leaf), or a sender [public key](#device-key) from the user document that they control. A key that is not the [enrolled](#enrollment) [leaf](#leaf) in this [log](#log) does not count. A key that is only inside the [seal](#seal) does not count either.

### 15. Show the wave

The [leaf](#leaf), the stamp, and the peer all check out. The phone folds the [wave](#wave) into the inbox and posts the local notice itself. This is the only path that puts a [wave](#wave) on screen.

### 16. Show nothing

The [leaf](#leaf) is missing, the [hash](#hash) does not match, the [seal](#seal) does not open, or the stamp is not the [enrolled](#enrollment) sign key for this peer. The phone drops the copy. There is no unverified row and no "could not verify" banner. A banner would still be a delivery.

### 17. readLikes

The recipient may also load `likeList`. A [man in the middle](#man-in-the-middle) can put a [wave](#wave) in that [cache](#cache) that the [log](#log) does not have. The [cache](#cache) is not drawn. A row with no accepted [leaf](#leaf) stays off the screen. A live [leaf](#leaf) the [cache](#cache) omitted is still shown, because the screen follows the [fold](#fold).

### 18. withdrawLike

The sender signs `withdraw` over the original event id and calls `withdrawLike`. A [man in the middle](#man-in-the-middle) can name a different event. The stamp names the event, so the function rejects the swap. The original [leaf](#leaf) stays until its [grace](#grace) ends.

### 19. Create both withdraw copies

Same [transaction](#transaction) as steps 20 and 21. A new [leaf](#leaf) points at the [wave](#wave), one copy for each person. The [wave](#wave) copies stay through the [grace](#grace). The [operator](#operator) can append a [withdraw](#withdraw) the sender never signed. Step 23 rejects that, because the [withdraw](#withdraw) must carry the sender's stamp.

### 20. Delete the cache row

Same [transaction](#transaction). The recipient row and the sender's `sent` key are removed. The empty [cache](#cache) slot is the [fold](#fold) of "liked, then [withdrawn](#withdraw)". It is not a claim that the [wave](#wave) never existed. The story is the two [leaves](#leaf), and they stay through the [grace](#grace).

### 21. The withdraw copy wakes the recipient

Same [transaction](#transaction). The recipient's [withdraw](#withdraw) copy is the [pointer](#pointer), so they are told. The [operator](#operator) can omit it. The sender's [inclusion proof](#inclusion-proof) then fails, because the recipient's tree does not contain the [withdraw](#withdraw). Step 26 reads this phone's own [leaves](#leaf).

### 22. The listener signals the withdraw

The same listener as step 12 fires for the new copy. The phone does not guess that the [wave](#wave) was [withdrawn](#withdraw) because a row disappeared. It reads the new [leaf](#leaf).

### 23. Read the withdraw leaf

The recipient reads their [withdraw](#withdraw) copy and checks that it is a [withdraw](#withdraw), that it points at the [wave](#wave) they already accepted, and that the sender's sign key stamped it. An [expiry](#expiry) is the same shape, stamped by the [log key](#log-key) instead of the sender.

### 24. Tell them the wave was withdrawn

The stamp checks out. The phone takes the [wave](#wave) out of the live inbox and posts its own notice. The original [leaf](#leaf) remains through the [grace](#grace), so the person can still show that the [wave](#wave) was recorded and then [withdrawn](#withdraw). Step 32 is that window. Step 33 is the end of it.

### 25. Show nothing on a bad withdraw

The [leaf](#leaf) is missing or the sender did not stamp it. The phone does not treat the [wave](#wave) as [withdrawn](#withdraw). A forged [withdraw](#withdraw) cannot clear a real [wave](#wave).

### 26. On open, read this phone's leaves

Each time the app opens, the phone reads the new documents in its own [leaf list](#leaf-list). It rebuilds its [Merkle root](#merkle-root) from the SHA-512 [hashes](#hash) and keeps them when an [inclusion proof](#inclusion-proof) puts that [root](#merkle-root) under the [head](#head)'s [root](#merkle-root). It stores those [hashes](#hash). [Leaves](#leaf) already accepted stay on the phone, so a later check reads the [head](#head) and the copies it does not have yet. A [man in the middle](#man-in-the-middle) can omit a copy. Hiding one of this phone's in-grace [leaves](#leaf) means a rebuilt [root](#merkle-root) that is not under the [head](#head), which steps 30, 31, and 36 reject. The sender's [inclusion proof](#inclusion-proof) fails when the other person's tree omits the [leaf](#leaf). A [seq](#seq) whose [grace](#grace) has ended is absent on purpose. The person does not decide to audit. The phone does it. The same open reads [totals](#totals) and runs [the second check](#the-second-check).

### 27. Daily anchor of the head root

Once a day the function gives [OpenTimestamps](#opentimestamps) the newest [head](#head)'s SHA-512 [Merkle root](#merkle-root). The proof from that 64-byte root to a [Bitcoin transaction](#bitcoin-transaction) is SHA-256. This is the publication. A signed Firebase [head](#head) is not.

### 28. Sender fetches the head and the timestamp proof

The sender downloads the [head](#head) and the [OpenTimestamps](#opentimestamps) proof from the project. A [man in the middle](#man-in-the-middle) can serve a second history stamped by the real [log key](#log-key), plus a fake proof. The [pin](#pin) makes the phone reject a [head](#head) stamped by any other key. It does not stop the [operator](#operator), who holds the [log key](#log-key). The proof is not trusted because the project served it.

### 29. Recipient fetches the same head and proof

The recipient does the same fetch. If the two phones accepted different [heads](#head) from the project, steps 30 and 31 pull them back to the one [root](#merkle-root) Bitcoin committed. A split view fails there, not here.

### 30. Sender confirms the transaction is in a block

The sender starts from the SHA-512 [root](#merkle-root), recomputes the [OpenTimestamps](#opentimestamps) SHA-256 steps, gets the [Bitcoin transaction](#bitcoin-transaction) id, and asks the Bitcoin network whether that transaction is in a [block](#block). Firebase is not the source of the [block header](#block). A [man in the middle](#man-in-the-middle) on the header source can bless a fake [root](#merkle-root), which is why the headers come from the Bitcoin network. A later [head](#head) in the same [epoch](#epoch) has to keep every [leaf](#leaf) this phone already accepted. Every later [head](#head) names the last [anchored](#anchor) [root](#merkle-root) this phone confirmed. The first [anchor](#anchor) has no earlier [root](#merkle-root) to name. The phone stores the [hash](#hash) of every [leaf](#leaf) from its own [leaf list](#leaf-list) it accepts. A [seq](#seq) the [anchor](#anchor) does not cover stays [pending](#pending) and off the settled inbox.

### 31. Recipient confirms the same block

The recipient runs the same Bitcoin check. Both phones are now looking at one [root](#merkle-root). A rewritten [log](#log) is a different [Bitcoin transaction](#bitcoin-transaction), and neither phone follows it. After a reinstall, a phone with no saved [root](#merkle-root) takes the [head](#head) Bitcoin currently commits to, which is the current [epoch](#epoch). It cannot see [leaves](#leaf) whose [grace](#grace) already ended.

### 32. The grace holds both leaves

The [withdraw](#withdraw) takes the [wave](#wave) off the screen. The [like](#wave) [leaf](#leaf) and the [withdraw](#withdraw) [leaf](#leaf) stay for 48 hours after that. That is their [grace](#grace). Through those 48 hours the person can still show that the [wave](#wave) was recorded and then [withdrawn](#withdraw).

### 33. Delete the leaves when the grace ends

The function deletes both copies of the [like](#wave) and both copies of the [withdraw](#withdraw). This is the scheduled delete. The same delete adds one to `closed.likes` on the sender's [totals](#totals) for that like, and one to `closed.matches` on each account when a match's copies are deleted. A check of those [leaves](#leaf) is no longer possible. The screen already lost the row when the [withdraw](#withdraw) was accepted. Deleting a [leaf](#leaf) that is still inside its [grace](#grace) is not this step. Step 36 rejects that [head](#head). An event id can be created again after that delete. The phone rejects a [leaf](#leaf) whose signed `clientTime` is older than the longest [grace](#grace), about five days, measured from the server's `at`.

### 34. Publish the next epoch

The function builds each person's new tree from the [leaves](#leaf) that remain, in [seq](#seq) order, with the same bytes. The new [head](#head) names the last [anchored](#anchor) [root](#merkle-root) in `prevRoot` and lists the [seqs](#seq) it removed. Inside an [epoch](#epoch) a person's later tree only adds [leaves](#leaf). This [head](#head) starts a new [epoch](#epoch), so it does not carry a [consistency proof](#consistency-proof) to the old tree.

### 35. Anchor the new epoch

The next daily [anchor](#anchor) commits the new [epoch](#epoch)'s SHA-512 [root](#merkle-root) into a new [Bitcoin transaction](#bitcoin-transaction). [Leaves](#leaf) appended after that stamp stay [pending](#pending) until the following stamp. The new transaction is the publication of this [epoch](#epoch). The phone accepts it because the [head](#head) names the [root](#merkle-root) it already confirmed.

### 36. Sender accepts the epoch

The sender compares their own tree with the [hashes](#hash) stored at step 30. This check is on the [anchored](#anchor) [head](#head) from step 35. A signed Firebase [head](#head) that Bitcoin has not confirmed stays [pending](#pending). `prevRoot` has to be the [root](#merkle-root) this phone confirmed. Every stored [hash](#hash) whose [grace](#grace) is still open has to be in this phone's tree with the same bytes. Every removed [seq](#seq) has to be one whose [grace](#grace) this phone agrees has ended. A tree that drops one of this phone's in-grace [leaves](#leaf), or that names a different [root](#merkle-root), is rejected. The [like](#wave) and the [withdraw](#withdraw) from this diagram are past their [grace](#grace), so their absence is expected.

### 37. Recipient accepts the same epoch

The recipient runs the same comparison on their own [leaves](#leaf). Both phones follow the new [epoch](#epoch) only when it names the [root](#merkle-root) they already confirmed and still includes every [leaf](#leaf) of theirs inside its [grace](#grace). A [leaf](#leaf) whose [grace](#grace) has ended may be absent. A phone that never saw a [leaf](#leaf) before it was deleted cannot tell that it was left out.

## Checks

The sequence above is the check. The bytes that moved are in [what goes in a leaf](#what-goes-in-a-leaf).

- Step 3 refuses the account when the enrollment leaf holds a different sign key or a different seal key.
- A like or a withdraw is accepted only when the stamp verifies under the enrolled sign key already in the log.
- The sender's screen says the wave went out only after the leaf they read back, the seal naming the peer they signed, and the inclusion proof for the other person's tree all agree. A changed key, a changed peer, a missing leaf, or a dropped call fails that, and the screen does not say it was sent.
- The recipient shows a wave only after their seal opens, the stamp matches the enrolled sign key, and the signed peer is this account. Anything else shows nothing.
- A match leaf still has to name two reciprocal live waves. The log key signs the match. The device sign key does not. Swapping a device key does not create a match.
- Pending leaves stay off the settled inbox until an anchor this phone has confirmed covers them. A forged read-back that is consistent with itself stays pending, and the phone says the wave was not published when the anchor omits it.
- [Totals](#totals) count what the function committed and what it refused. [The second check](#the-second-check) compares that count with the phone. A gap raises an alarm. The numbers do not show or hide a wave.

<a id="the-second-check"></a>
## The second check

The sequence is the check that decides what the phone shows. A bug in that check shows nothing, and the empty screen looks the same as a [wave](#wave) that was never sent. [Totals](#totals) are a second count, written by the function, so that gap is visible.

`appended` moves in the same [transaction](#transaction) as the two [leaf](#leaf) copies. One like adds one to the sender's `appended.likes`. One [match](#match) adds one to `appended.matches` on each of the two accounts, in the transaction that writes the two match copies. A [withdraw](#withdraw) or an [expiry](#expiry) leaves the number where it is. A rolled-back transaction leaves it where it is. The function adds one inside the transaction. Two likes committing together each add one.

`refused` moves when the function turns a call away before it creates a [leaf](#leaf). The reasons are a bad stamp, not [enrolled](#enrollment), inbox full, a duplicate event id, and the usage cap. Each reason has its own count, for likes and for matches. This write is the refusal's own commit, because there is no [leaf](#leaf) to commit with. The call still returns the error if the count write fails. A call the network drops never reaches the function, so `refused` stays still.

`closed` moves in the [grace](#grace) delete, step 33. One like this person sent adds one to the sender's `closed.likes`. One match adds one to `closed.matches` on each account. The delete of a [withdraw](#withdraw) copy does not add a second time.

The phone keeps a local tally of likes it sent and matches it took part in.

- **Settled.** The [leaf](#leaf) passed the checks and an [anchor](#anchor) this phone confirmed covers it. A later [withdraw](#withdraw) or [expiry](#expiry) that also passed stays in this tally. The [wave](#wave) can be off the screen and still be settled.
- **Pending.** The phone has the [leaf](#leaf) under a signed [head](#head), and an [anchor](#anchor) this phone has confirmed does not cover it yet. When a later [anchor](#anchor) covers it, the tally moves it to settled. When that [anchor](#anchor) omits it, the tally moves it to rejected.
- **Rejected.** The phone dropped the [leaf](#leaf). The reason is the [hash](#hash), the [seal](#seal), the stamp, the [inclusion proof](#inclusion-proof), or an [anchor](#anchor) that omitted it.
- **Unread.** `appended` minus those three. This phone has not classified that many yet.

On each open the phone reads its own totals and compares. For likes, and again for matches, `appended` equals settled plus pending plus rejected plus unread. A gap means a [leaf](#leaf) was committed and this phone has no classification for it, or the phone classified a [leaf](#leaf) the function never counted. `appended` sitting still while `refused` rises means the function is turning people away before the [log](#log). The screen still follows the [fold](#fold). Neither number shows a [wave](#wave) or hides one.

The live inbox is the [fold](#fold). It shrinks when a [withdraw](#withdraw), an [expiry](#expiry), or the 24 hour timer takes a row off the screen. That size is what is live now. It is a different number from `appended`.

Two failures leave `appended` looking healthy. [Pending](#pending) [leaves](#leaf) stay off the settled inbox until the daily [anchor](#anchor). If that job stops, `appended` keeps rising and the settled inbox does not. The alarm is the age of the last [anchor](#anchor) this phone confirmed. Past one day, plus the wait for that [Bitcoin transaction](#bitcoin-transaction) to sit in a [block](#block), the [log](#log) is holding new [leaves](#leaf) off the settled inbox. A skipped recipient copy can sit in the sender's `appended` while the other person has no [leaf](#leaf). The sender's [inclusion proof](#inclusion-proof) fails, and the phone counts that like as rejected. The total alone does not name the skipped copy.

While the copies are still inside [grace](#grace), recount the like copies on this account whose admin [opening](#opening) carries a `senderPub` equal to the sign key in this account's [enrollment](#enrollment) [leaf](#leaf). That count plus `closed.likes` equals `appended.likes`. Matches use the same comparison on both accounts: match copies still present plus `closed.matches` equals `appended.matches`. After [grace](#grace) the copies are gone, and the totals document is the remaining record of how many were committed. A reinstall clears the phone tally, the comparison holds with everything unread, and it stays quiet until new events arrive. The grace recount does not use the phone, so it still works until those copies are deleted.

The [operator](#operator) can write this document. The totals catch a bug in the function. The [leaf](#leaf) checks, the [inclusion proof](#inclusion-proof), and the [anchor](#anchor) stay the check on the operator. A forged total raises an alarm and does not settle a [wave](#wave). Only the functions write the document. The owner reads it.

## Cost

Firestore Standard in `nam5`, December 2026 list prices. Reads, writes, and deletes are per document, so those counts do not move. Downloads are per byte, so those do.

One like that expires is still 4 leaf writes and, after the grace, 4 deletes. The two like copies are about 7 KB each. The two expire copies are about 4.5 KB each. Both phones together download about 23 KB, against about 8 KB in the other plan. [Totals](#totals) add one write when the like is appended and one write when `closed` moves at the end of [grace](#grace). A refusal is one write and no [leaf](#leaf). A [match](#match) adds one totals write on each account in that same [transaction](#transaction). At 28.5 million likes a day, the two extra like writes are about $3,000 a month at $0.18 per 100,000 writes. The totals document is a few dozen bytes, so the download rows below do not move.

| Likes a day | Download a month | Download cost |
| --- | --- | --- |
| 100 | under 1 GiB | about $0 |
| 1,000 | under 1 GiB | about $0 |
| 10,000 | about 6 GiB | about $0 |
| 4.2 million | about 2,700 GiB | about $320 |
| 8.5 million | about 5,500 GiB | about $650 |
| 14.2 million | about 9,100 GiB | about $1,100 |
| 28.5 million | about 18,000 GiB | about $2,200 |

The other plan's tier table already prices the reads, writes, and deletes. At its Tier 3 row those are about $6,200, $2,100, and $700. Downloads there were about $700 for about 8 KB a like. Here they are about $2,200. One phone at that maximum, sending and receiving 285 likes a day, downloads about 6.6 MB that day, against about 2.3 MB.

Each head carries a 2,420-byte signature. At the other plan's figure of one hundred head reads a day across 100,000 phones, the extra download is about $80 a month.

The SHA-512 fingerprints add 32 bytes to each copy and, on a busy day, about 1 KB to the inclusion proof. At 28.5 million likes a day that is about $100 more of download. The rows above stay inside the same rounded figures. Under about 10,000 likes a day the extra stays inside the free download allowance.

The log key adds one software signing operation per server leaf. Both copies store that one signature. Cloud KMS charges $0.03 per 10,000 cryptographic operations. One expire signature for each of 28.5 million likes a day is about $2,600 a month. A match and an expire-match add their own signatures on top of that. The other plan signs the same leaves and does not put this line in its table.

## What stays out

The operator can still refuse to append, and can still sign a second history with the log key. The phone still treats an unanchored leaf as pending, and still rejects a history that does not name the last Bitcoin root it confirmed. Harvesting the ciphertext and breaking ML-KEM-512 later is the attack category 1 claims to price. The bytes are deleted at the end of the grace. A copy someone kept can be attacked on that clock. The log still cannot prove an action the signer never successfully submitted.
