# Math

The arithmetic behind each numbered step in the [sequence](plan_2.md#sequence). A stamp shows who approved a message. A seal hides the opening. A hash names bytes without storing them. The toy column uses ordinary multiplication so each slot has a value. The real algorithms use long lists of numbers and wrap at a large prime. The slots are the same.

## Vidoes

Stamp and seal together. How Lattice-Based Encryption Actually Works (https://www.youtube.com/watch?v=GT8kt06ETQI) (Another Roof, 40 minutes). Lattices start at 6:13, the seal math (Kyber, which is ML-KEM) at 21:03, and the stamp math (Dilithium, which is ML-DSA) at 32:53. This is the one to watch first.

The stamp check. Dilithium Signatures (ML-DSA) (https://www.youtube.com/watch?v=JvqUS8Ai87g) (Cryptography 101, 9 minutes). This is the line A·z − c·t, the high digits, and the hash that has to come back as c. The same check with a small toy, then the real scheme, is V3a (https://www.youtube.com/watch?v=DCtwD_mN680) and V3b (https://www.youtube.com/watch?v=OjwIHloFyOY) in Alfred Menezes's course. Those are classroom lectures.

The seal open. Kyber-PKE (simplified) (https://www.youtube.com/watch?v=nlGjqGdkmfI) (Menezes, V2a). This is u and v, then v − s·u rounded back to the secret m. V2d (https://www.youtube.com/watch?v=srCXNBWsCkA) is the step that turns that secret into the 32-byte AES key.

The hash. SHA: Secure Hashing Algorithm (https://www.youtube.com/watch?v=DMtFhACPnTY) (Computerphile, 10 minutes) is the idea: same bytes in, same short name out, one changed byte, a different name. How Does SHA-256 Work? (https://www.youtube.com/watch?v=f9EbD6iY9zI) (learnmeabitcoin, 23 minutes) does one hash by hand. SHA-512, which names each leaf, is that same recipe with a 64-byte result. The Bitcoin path uses SHA-256.

The tree. The Blockchain & Bitcoin (https://www.youtube.com/watch?v=qcuc3rgwZAE) (Computerphile), from 4:21. Pairwise hashing up to one root, and checking a leaf with the sibling hashes. At 6:46 the drawing pairs the last leaf with the wrong sibling. An odd leaf is hashed with a copy of itself.

The scan-key tag. Securing Stream Ciphers (HMAC) (https://www.youtube.com/watch?v=wlSG3pEiQdc) (Computerphile, 9 minutes). A hash that also takes a secret, which is what turns the event id into those 8 tag bytes.

The opening cipher. AES Explained (https://www.youtube.com/watch?v=O4xNJsjtN6E) (Computerphile, 14 minutes). The seal uses that cipher with the recovered 32-byte key. The 16-byte tag is the check that the key was right.

The Bitcoin anchor. But how does bitcoin actually work? (https://www.youtube.com/watch?v=bBC-nXj3Ng4) (3Blue1Brown). The part that matters is the header hash having to land under a target. The phone recomputes the SHA-256 steps from the root to a transaction, then checks that this header work is real.

## Symbols

A scalar is one whole number. A vector is a list of scalars. In the toy every list has length 1, so a vector is just a number.

| Symbol | Kind | What it is | Toy |
| --- | --- | --- | --- |
| `M` | bytes | The message being stamped. Enrollment stamps both public halves. A like stamps the version line, `like`, the event id, the peer, and the phone's clock. | the peer string |
| `s` | number | The sign secret. It stays on the phone. | `3` |
| `e` | number | Small noise mixed into the public value. It stays on the phone. | `1` |
| `A` | number | A public multiplier. In the real stamp it is a grid of polynomials made from a public seed. | `7` |
| `t` | number | The public sign value. `t = A·s + e`. The leaf stores this, not `s`. | `22` |
| `y` | number | A one-time mask. The phone discards it. | `4` |
| `w` | number | `A·y`. The phone hashes the high part of `w` with `M`. | `28` |
| `c` | number | The challenge. `H(high part of w, M)`. Anyone can recompute the hash. The toy fixes it at `2` for this `M`. | `2` |
| `z` | number | The stamp value the leaf stores. `z = y + c·s`. | `10` |
| `q` | number | The wrap point for the toy. Real ML-DSA-44 wraps at `8380417`. | `100` |
| `s2` | number | The seal secret. A different secret from `s`. It stays on the phone. | `3` |
| `e2` | number | Small noise in the seal public value. | `1` |
| `A2` | number | The public multiplier for the seal. | `5` |
| `t2` | number | The public seal value. `t2 = A2·s2 + e2`. | `16` |
| `r` | number | A one-time seal mask. The function discards it. | `2` |
| `e3`, `e4` | numbers | Small noise added while sealing. | `1` and `2` |
| `m` | number | The fresh secret inside one seal. Real ML-KEM turns the recovered secret into 32 bytes. | `5` |
| `u`, `v` | numbers | The sealed form of `m`. The leaf stores these. | `11` and `39` |
| `K` | 32 bytes | The AES key both sides end up with. In the toy, `K` is the recovered `m`. | `5` |
| `H` | function | A hash. Same bytes in, same bytes out. One changed byte, a different output. SHA-512 returns 64 bytes. SHA-256 returns 32. | sum of the numbers, mod `100` |

`·` multiplies two numbers. `c·s` is `2·3 = 6`.

`+` adds. `y + c·s` is `4 + 6 = 10`.

The leaf holds the public values and the stamp or the seal. The phone keeps `s`, `e`, `s2`, and `e2`.

The real stamp is ML-DSA-44. The public half is 1,312 bytes. The stamp is 2,420 bytes. Each "number" above is a polynomial with 256 coefficients, and `A` is a 4 by 4 grid of those polynomials. The secret coefficients are small, in `-2 … 2`. The challenge `c` has 39 entries of `+1` or `-1` and the rest zeros.

The real seal is ML-KEM-512. The public half is 800 bytes. The ciphertext is 768 bytes. `A2` is a 2 by 2 grid. The wrap point is `3329`. The recovered secret is hashed into the 32-byte AES key.

## The stamp check

The signer computes `w = A·y = 7·4 = 28`. The high part of `28` is the tens digit, `2`. For this message the hash of that digit and `M` is the toy challenge `c = 2`.

```
z = y + c·s = 4 + 2·3 = 10
```

The leaf stores `z` and `c`. A reader has `A`, `t`, `z`, `c`, and `M`.

```
A·z - c·t = 7·10 - 2·22 = 70 - 44 = 26
```

`26` and the signer's `w = 28` differ by `c·e = 2`. The tens digit of both is `2`. The reader hashes that digit with `M` and checks that the hash is `c`.

The same line with the symbols, before the toy numbers:

```
A·z - c·t = A·(y + c·s) - c·(A·s + e) = A·y - c·e
```

`A·y - c·e` is `w` with a small error. The high part survives the error. A different `M` produces a different hash, so it does not come back as `c`. A `z` built without `s` does not land on that same high part.

## The seal open

The function seals to the public value `t2`. It picks a fresh `m` and fresh noise.

```
u = A2·r + e3 = 5·2 + 1 = 11
v = t2·r + e4 + m = 16·2 + 2 + 5 = 39
```

The leaf stores `u` and `v`. The phone has `s2`.

```
v - s2·u = 39 - 3·11 = 39 - 33 = 6
```

`6` is nearer to `5` than to `0`, so the phone recovers `m = 5`. That value is `K`, the AES key.

The same line with the symbols:

```
v - s2·u = m + e2·r + e4 - s2·e3
```

The extra terms are small. Rounding removes them. A phone with a different `s2` gets a number that does not round back to `m`, and the AES tag fails.

## The tree

A leaf hash mixes a leading zero so a leaf and a parent cannot collide by accident.

```
leaf hash  = H(0, leaf bytes)
parent     = H(1, left, right)
```

Toy, with `H` equal to the sum mod `100`. Two leaves stand in for two hashes, `10` and `25`.

```
parent = (1 + 10 + 25) mod 100 = 36
```

The inclusion proof for the first leaf is the sibling `25`. The phone recomputes `(1 + 10 + 25) = 36` and checks it against the root. A changed leaf moves the sum, and the root no longer matches. The real `H` for this tree is SHA-512, so each hash is 64 bytes. The shape of the proof is the same.

## Steps

### 1. Enroll both public keys

The phone draws two seeds. The sign seed is 32 bytes. The seal seed is 64 bytes, the pair `d` and `z` from FIPS 203. Each seed expands into a secret and a public value.

```
t  = A·s + e
t2 = A2·s2 + e2
```

Step 1 sends `t` and `t2`. It does not send `s` or `s2`. In the toy those public values are `22` and `16`. On the wire they are 1,312 bytes and 800 bytes.

### 2. Append the enrollment leaf

The message `M` is the version line plus both public halves. The phone runs the stamp and produces `z` and `c`. The function writes the public halves and the stamp into one leaf. The check is the stamp check above. In the toy, a reader recomputes `A·z - c·t = 26`, takes the tens digit `2`, and checks that the hash of `2` and `M` is `c`.

### 3. Read the enrollment leaf back

The phone compares the two public values in the leaf with the two it just generated. In the toy that is `t = 22` and `t2 = 16`. One changed value fails the comparison. The phone also runs the stamp check, so a leaf whose stamp was made under some other secret fails even when the bytes look plausible.

### 4. Sign the wave

`M` is now this exact string.

```
localizable-like-v2
like
<eventId hex>
<peerUid>
<clientTime ms>
```

A new `M` means a new `w`, a new `c`, and a new `z`. The peer is inside `M`. A stamp made for one peer does not verify for another, because the hash that produces `c` covered the original peer.

### 5. Call giveLike

The function has the enrolled `t` from step 2. It runs the same stamp check on the `M` it builds from the arguments. The signed peer and the peer argument are the same bytes, or the call is rejected. A changed `z` fails `A·z - c·t` the way `z = 11` does in the toy: `7·11 - 2·22 = 33`, tens digit `3`, and the hash of `3` is not `c`.

### 6. Create both like copies

Three new calculations, one per copy of the bytes.

The leaf hash is `H(0, leaf bytes)` with SHA-512. Both copies carry the same leaf bytes, so both hashes match.

Each tag is the first 8 bytes of HMAC-SHA256 of the event id under that person's scan key. HMAC is SHA-256 with the secret mixed in. The same scan key and the same event id always give the same 8 bytes. The function builds one tag for the sender and one for the recipient. A reader without the scan key cannot tell which person a tag belongs to.

Each seal is a fresh `u`, `v` for that person's `t2`, then AES-256-GCM of the opening under `K`. The sender's opening does not include the sign public key. The recipient's opening does. The nonce is twelve zero bytes because this `K` is used once. The GCM tag is 16 bytes. In the toy the recipient's seal is `u = 11`, `v = 39`.

### 7. Write the cache row

No new arithmetic. The row is a copy of the fold, not an input to `H` or to the stamp.

### 8. The recipient copy wakes the phone

No new arithmetic. The document id is the event id. The phone does not trust the wake. The check is step 14.

### 9. Return seq and leaf hash

The function returns the counter `seq` and the 64-byte leaf hash from step 6. A returned hash is 64 bytes that claim to be `H(0, leaf bytes)`. The sender does not accept the claim from this reply.

### 10. Read that leaf

The sender hashes the leaf bytes it read. `H(0, leaf bytes)` has to equal the 64 bytes from step 9, and the same 64 bytes have to sit in the recipient's tree. The inclusion proof is the sibling list from [the tree](#the-tree). The phone walks from the leaf hash to the recipient's root and then to the head's root.

### 11. The seal must name the signed peer

The sender opens its own seal with `s2`. In the toy, `39 - 3·11 = 6`, which rounds to `m = 5`, and AES opens under that key. The opening names a peer. That peer has to be the peer inside `M` from step 4. A seal that opens onto a different peer is a different wave.

### 12. The recipient copy signals a new leaf

No new arithmetic. The signal carries an event id. The phone reads the leaf before it shows anything.

### 13. Data push with that event id

No new arithmetic. The push carries the same event id. Tray text is not a stamp and not a hash.

### 14. Recipient reads their copy

The recipient does three checks.

The leaf hash matches the bytes, as in step 10.

The seal opens with this phone's `s2`. The opening contains the sender's sign public value. In the toy that value has to be `t = 22`, the enrolled one, not a `t` that appears only inside the seal.

The stamp checks under that enrolled `t`, with this account as the peer inside `M`. The tens digit of `A·z - c·t` hashes with `M` back to `c`.

### 15. Show the wave

No new arithmetic. All three checks in step 14 met. The phone may show the wave.

### 16. Show nothing

A failed check. A wrong hash, a seal that does not round back to `m`, or a stamp whose high part does not hash to `c`. The phone shows nothing.

### 17. readLikes

No new arithmetic. The cache row is not hashed into the leaf and is not stamped. A row with no accepted leaf has no `z` to check.

### 18. withdrawLike

`M` is the withdraw string. The kind is `withdraw`. The reference is the original event id.

```
localizable-like-v2
withdraw
<original eventId hex>
<clientTime ms>
```

The phone produces a new `z` and a new `c` under the same `s`. A withdraw stamped for a different event id has a different `M`, so its `c` does not match.

### 19. Create both withdraw copies

Same three calculations as step 6, on the new leaf bytes. The original like leaf stays in the tree until its grace ends. Its hash does not change, because a leaf is not edited.

### 20. Delete the cache row

No new arithmetic. Removing the row does not remove the leaf hash from the tree.

### 21. The withdraw copy wakes the recipient

No new arithmetic. Same wake as step 8, for the new event id.

### 22. The listener signals the withdraw

No new arithmetic. The phone reads the new leaf. A missing cache row is not a stamp.

### 23. Read the withdraw leaf

The recipient checks the hash, opens the seal, and runs the stamp check. The kind is `withdraw`. The reference inside the opening is the wave already accepted. The stamp is under the sender's enrolled `t`. An expiry is the same shape with the log key's public value in place of `t`. The log key's secret never leaves Cloud KMS. The check is the same `A·z - c·t` line.

### 24. Tell them the wave was withdrawn

No new arithmetic. The stamp in step 23 met. The original leaf is still in the tree. Its hash is unchanged.

### 25. Show nothing on a bad withdraw

The stamp check failed, or the leaf hash failed. The wave stays. A `z` built without the sender's `s` does not produce the high part that hashes to `c`.

### 26. On open, read this phone's leaves

The phone hashes each of its own leaves with `H(0, leaf bytes)` and pairs them up with `H(1, left, right)` until it has its own root. The inclusion proof then places that root under the head's root. In the toy, leaves `10` and `25` rebuild the parent `36`. A missing in-grace leaf removes one of those inputs, and the rebuilt root is a different number.

### 27. Daily anchor of the head root

The head's root is the 64-byte SHA-512 value at the top of the tree. OpenTimestamps hashes that root through a list of SHA-256 steps until it reaches a Bitcoin transaction. The phone can recompute every step. The head itself is stamped by the log key, the same stamp check as a wave, with the pinned public value as `t`.

A large head is stamped on a 64-byte `μ`. Both sides build `μ` from the head bytes the way FIPS 204 section 6.2 specifies. The phone ignores a stamp over a `μ` it did not build from those bytes.

### 28. Sender fetches the head and the timestamp proof

No new arithmetic yet. The download is the head, its stamp, and the list of SHA-256 steps. The check is step 30.

### 29. Recipient fetches the same head and proof

The same download. Two phones that accept different heads still have to land on one transaction id in step 30 and step 31.

### 30. Sender confirms the transaction is in a block

The sender starts from the 64-byte root and applies each SHA-256 step in the proof. The last value is a transaction id. The sender asks the Bitcoin network for the block header that contains that transaction.

A block header is hashed with SHA-256 twice. The result has to be a number smaller than the target for that height. Changing the transaction changes the header, and the new header hash is not that small. The phone also checks that this head names the last anchored root it stored, and that every in-grace leaf hash it stored is still in its tree.

### 31. Recipient confirms the same block

The same recomputation. Both phones hold one transaction id and one header hash. A second history stamped by the log key produces a different root, so its SHA-256 steps end at a different transaction id.

### 32. The grace holds both leaves

No new arithmetic. The like hash and the withdraw hash both stay in the tree for 48 hours after the withdraw. The bytes do not change, so the hashes do not change.

### 33. Delete the leaves when the grace ends

The function deletes the copies. Those hashes leave the next tree. A leaf whose signed `clientTime` is older than about five days, measured from the server's `at`, is rejected. That is a comparison of two numbers, not a stamp.

### 34. Publish the next epoch

The function rebuilds each person's tree from the leaves that remain, in `seq` order, with the same bytes. Surviving leaves keep the hashes from step 26. The new head names the previous anchored root in `prevRoot` and is stamped by the log key.

### 35. Anchor the new epoch

The same OpenTimestamps calculation as step 27, on the new SHA-512 root. Leaves written after this stamp are not in the rooted hash yet.

### 36. Sender accepts the epoch

The sender compares stored hashes with the rebuilt tree. `prevRoot` equals the root confirmed at step 30. Every stored hash whose grace is still open appears with the same bytes. Every removed `seq` is one whose grace this phone already counts as ended. In the toy, a tree that drops the leaf `10` rebuilds a parent other than `36`, and the sender rejects it.

### 37. Recipient accepts the same epoch

The same comparison, on the recipient's own leaves and the recipient's own stored hashes.

## More notes

- [FIPS 204, ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 203, ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [Plan 2](plan_2.md)
