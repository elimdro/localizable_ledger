# Likes and matches, with the arithmetic

This is the sequence in [plan_2.md](plan_2.md). Each step keeps the plain account, then the arithmetic that step runs. `·` means multiply. The toy numbers stay fixed so the same wave can be followed from enrollment through the next chapter. A library computes the long lists. The equation a phone checks is the one written under the step.

The toy values:

| Role | Secret | Noise | Public grid | Public value |
| --- | --- | --- | --- | --- |
| Sign key | `s = 3` | `e = 1` | `A = 7` | `t = 22` |
| Sender's seal | `s2s = 4` | `e2s = 2` | `A2s = 6` | `t2s = 26` |
| Recipient's seal | `s2 = 3` | `e2 = 1` | `A2 = 5` | `t2 = 16` |
| Log key | `sL = 5` | `eL = 1` | `AL = 7` | `tL = 36` |

Leaf names, standing in for 64-byte SHA-512 results: enrollment `10`, like `40`, withdraw `30`. One-time masks are introduced in the step that draws them.

## The sequence

A wave and a withdrawal, from key enrollment through the Bitcoin anchor and the grace after the wave leaves the screen. A match stretches that grace. Each arrow is numbered. The note on an arrow is the man in the middle at that step: anyone who can answer a phone's read or change a request, including a network attacker and the operator. The same numbers are explained under the diagram.

The pointer participant is named Inbox. The name Box is a sequence-diagram keyword, and using it stops the diagram from rendering.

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

The sender's phone generates the two keys at the same time. The sign key will approve bytes. The seal key will open boxes locked to this phone. Step 1 sends only the two public halves. The secrets stay on the phone, each wrapped by a platform key that cannot be exported. Android and iOS do not keep these algorithms in the hardware keystore, so the wrap is what holds the seeds.

Publishing a public half does not let a stranger stamp or open. Stamping needs the sign secret. Opening needs the seal secret. The first stamp this sign key makes is the enrollment itself, in step 2, which says both public halves belong to the phone holding this secret. The same secret later stamps each wave and each withdraw.

A man in the middle who answers this call can store a different sign key, a different seal key, or both, and later stamp waves as this person or open what was sealed to them. Nothing on the user document stops that. The check is step 3.

**Math.** The sign algorithm is ML-DSA-44 (FIPS 204). The seal algorithm is ML-KEM-512 (FIPS 203). The phone draws the seeds from the platform generator and asks a library to expand them. The equations below are what that expansion computes.

The sign seed `ξ` is 32 random bytes. The library feeds SHAKE256 the seed followed by two single bytes, `k = 4` and `ℓ = 4`, and keeps 128 bytes. Those two bytes keep one seed from becoming two different parameter sets. The 128 bytes split into `ρ` (32), `ρ′` (64), and `K` (32). `ρ` rebuilds the public grid. `ρ′` rebuilds the secret and the noise. `K` is used later, inside a stamp, and stays on the phone.

In the toy the expansion is already done: secret `s = 3`, noise `e = 1`, public grid `A = 7`. The published value is

```
t = A·s + e = 7·3 + 1 = 22
```

The real secret is four lists of 256 numbers, each number only −2, −1, 0, 1, or 2. That is 1,024 numbers. The noise is another 1,024 numbers in the same range. The real grid `A` is 4 rows by 4 columns. Each cell is a list of 256 numbers on a clock of size `q = 8380417`. The leaf stores the 32-byte seed `ρ`, and anyone rebuilds the same 16 lists from it. Multiplying two lists shifts and adds, and anything past slot 256 is subtracted back at the front, because the lists live in the ring where `x^256 = −1`. The library does that multiply. The equation stays `t = A·s + e`.

A tiny grid, small enough to do by hand, shows the rule. It is a picture of the rule. It is not the phone's grid, and it is not the toy number 7.

```
grid     secret
1  2     3
3  0     1
```

```
top row:    1·3 + 2·1 = 5
bottom row: 3·3 + 0·1 = 9
```

The product is the column `(5, 9)`. The real sign grid does that with 4 rows and a list of 256 numbers in every cell. The toy replaces that product with `7·3 = 21`, then adds the noise: `21 + 1 = 22`.

The noise is what hides `s`. With no noise, `t = A·s` is a plain equation and `s` falls out, the way `21 = 7·s` gives `s = 3`. With noise, many secrets land near `t`, and finding the small one is the hard job. The toy is small enough that trying `s = 0, 1, 2, 3` still finds `s = 3`. The real lists are too long for that search.

The published sign half is 1,312 bytes: `ρ`, plus a shortened `t`. Shortening drops the low 13 bits of each number (`d = 13`), so `t = t1·2^13 + t0` and the public half stores `t1`. Step 2's stamp carries a hint that repairs that shortening.

The seal seed is 64 bytes, two 32-byte pieces `d` and `z`. The library hashes `d` followed by the single byte `k = 2` with SHA3-512. That byte is the rank of ML-KEM-512, one byte, not the four characters `0x02`. The hash splits into a public seed and a secret seed. The public seed rebuilds a 2 by 2 grid. The secret seed rebuilds a short secret and a short noise, coefficients from a centered binomial (`η1 = 3`). The spare piece `z` stays on the phone and is used only when a seal fails to open, which step 11 describes.

In the toy the sender's seal is already expanded:

```
t2s = A2s·s2s + e2s = 6·4 + 2 = 26
```

The recipient's seal, on the other phone, is the same construction with different numbers: `t2 = 5·3 + 1 = 16`. Each seal number lives on a clock of size `3329`. The published seal half is 800 bytes. Step 1 sends `t = 22` and `t2s = 26`. It does not send `s`, `s2s`, or `z`.

### 2. Append the enrollment leaf

The function writes one leaf. Its contents are both public halves, and the stamp over them. The signed string starts with `localizable-like-v2` and names both halves. Enrollment is a log event. It is not a field on the user document. A later wave is accepted only when its stamp checks under the sign key in this leaf. The enrollment leaf stays through the grace of each wave and each rotation that names it.

**Math.** The message `M_enroll` is the version line plus both public values, `t = 22` and `t2s = 26`. There is no extra word `enroll`, no event id, and no clock on that string. The phone stamps it with `s = 3`. The function writes the public values and the stamp. The function never holds `s`.

A stamp is public. It does not hide the message. It lets a later reader check that the phone which holds `s` approved these exact bytes.

Before the stamp math runs, the library builds 64 bytes called `μ`. It hashes the public key with SHAKE256 and keeps 64 bytes. Call that `tr`. In front of the message it puts two bytes: `0x00` (this is pure ML-DSA, not the pre-hash variant) and `0x00` (the context string is empty, so its length is 0). Then

```
μ = SHAKE256(tr || 0x00 || 0x00 || M_enroll, 64 bytes)
```

The stamp covers `μ`, not the raw letters. A changed message changes `μ`. A different public key changes `tr`, so a stamp made under one key does not transfer to another key. In the toy, `μ` is just "this message", and the file calls it `M_enroll`.

The phone draws a one-time mask `y = 4` and discards it after this stamp. The mask has the same shape as `s`. It multiplies the mask by the public grid:

```
w = A·y = 7·4 = 28
```

`A` is the same public grid as step 1. The real multiplication is the 4 by 4 spreadsheet of lists, applied to the mask's four lists. Each list entry is kept smaller than `γ1 = 2^17`.

The high part of a number is the front of it, the digits small noise will not change. In the toy that is the tens digit. `28` has tens digit `2` and ones digit `8`. The real high part uses `γ2 = (q − 1)/88`. The phone hashes that high part together with `μ`. The hash output for ML-DSA-44 is 32 bytes, then rebuilt into a list with 39 entries of `+1` or `−1` and the rest zeros (`τ = 39`). In the toy that hash returns the challenge

```
c = 2
```

The phone folds the secret in behind the mask:

```
z = y + c·s = 4 + 2·3 = 10
```

The stamp stored on the leaf is the pair `(z, c) = (10, 2)`, plus a short hint that tells the reader how the shortened public value `t1` rounds. The real stamp is 2,420 bytes: the 32-byte challenge, the response `z`, and the hint. The mask `y` is not stored. The secret `s` is not stored. The library also mixes `K`, a fresh 32-byte `rnd`, and `μ` to choose the mask, so two stamps of the same text differ and both can still check. Compare them by running the check, not by expecting the same bytes.

The mask is there so `s` does not fall out of `z`. Publishing `z = c·s` with no mask would let a reader undo the multiplication and get `s`. Adding a fresh `y` hides `s`. Throwing `y` away means nobody can subtract it back out.

A reader checks the stamp with public values only. Multiply the public grid by `z`, then subtract `c` times the public value:

```
A·z − c·t = 7·10 − 2·22 = 70 − 44 = 26
```

The signer had computed `w = 28`. The reader got `26`. Expand the same line:

```
A·z − c·t
  = A·(y + c·s) − c·(A·s + e)
  = A·y + A·c·s − c·A·s − c·e
  = A·y − c·e
  = w − c·e
```

`A·c·s` is added and then subtracted, so it cancels. What is left is `w` with a dent from the noise. The dent is `c·e = 2·1 = 2`. So `28 − 2 = 26`. The tens digit of `28` is `2`. The tens digit of `26` is `2`. The noise changed the ones digit and left the tens digit alone.

On the real key the reader does not have full `t`. The check is `A·z − c·t1·2^13`, then the hint repairs the high bits. Those high bits are hashed with `μ`. The result has to equal the stored challenge. The reader also rejects the stamp when `z` is too large (`‖z‖∞ ≥ γ1 − β`, and `β = 39·2 = 78`) or the hint has more than `ω = 80` ones. The library does those bounds. The toy examples below are already the survivors: the phone discards a mask when `z` would be too large or the noise would flip the high part, and draws another.

The reader hashes that tens digit with `M_enroll`. The toy hash returns `2`. The stored challenge is `c = 2`. They match. The reader never recovers `s`. The check is only "does the high part hash back to the stored `c`?"

A wrong `z`, built without `s`, moves the high part. With `z = 16` and the same `c = 2`:

```
7·16 − 2·22 = 112 − 44 = 68
```

The tens digit is `6`, not `2`. The hash of `6` with `M_enroll` is not `2`. The stamp fails. The toy tens digit is coarse, so a nearby wrong `z` can sometimes keep the same tens digit. In the real stamp the high part is most of each number and the noise is only a few low bits, so a wrong `z` moves the high part.

A wrong message leaves the check value at `26`, because that line does not contain the message. The message enters when the high part is hashed. The hash of tens digit `2` with a different message is not `2`.

The leaf also gets a name, used by later tree steps:

```
leaf hash = SHA-512(0x00 || leaf bytes) = 10
```

SHA-512 takes any number of bytes and returns 64 bytes. The same bytes always return the same 64. One changed byte returns a different 64. You cannot run it backwards and recover the leaf. The leading byte `0x00` is part of the input so a leaf name and a parent name cannot be swapped by lining the bytes up. In the toy this enrollment leaf's name is `10`.

### 3. Read the enrollment leaf back

The sender reads their enrollment copy and checks that both public halves inside it are the halves this phone just generated. The sender also checks the stamp: it has to be a stamp this phone's sign key would have produced over those halves.

If a man in the middle swapped either key at step 1, this read fails and the phone refuses the account. The sender does not trust the function's reply. The sender trusts the leaf it can read.

This comparison does not, by itself, prove which log the leaf was read from. A man in the middle who saved both public halves and the stamp at step 1 can show those same bytes back here. The leaf still has to sit under a head the phone will keep. That is steps 27 through 31, explained in the question under step 6.

**Math.** The phone compares the public values with the ones it just generated.

```
leaf's t    ?=  22
leaf's t2s  ?=  26
```

`t` is `A·s + e` from step 1. `t2s` is `A2s·s2s + e2s`. One changed byte fails the comparison.

The phone reruns the stamp check from step 2. The public grid is `A = 7`, the stamp is `(z, c) = (10, 2)`, and the public value is `t = 22`.

```
A·z − c·t = 7·10 − 2·22 = 26
```

That `26` is the signer's `w = 28` minus the dent `c·e = 2`. The tens digit of `26` is `2`. Hashing that digit with `M_enroll` returns `2`, which is the stored `c`. The same cancellation as step 2 applies: the terms with `s` drop out, and a stamp made under some other secret does not land on that high part. The phone refuses the account.

A man in the middle who saved `t`, `t2s`, and the stamp at step 1 can show those same bytes back here, and this arithmetic still passes, because the stamp really was made with `s = 3`. Steps 27 through 31 are the check that this leaf's name sits under a Bitcoin-anchored root.

### 4. Sign the wave

The phone draws an event id, a fresh name for this one wave. It stamps a fixed string: `localizable-like-v2`, the word `like`, that event id, the other person's id, and the phone's clock. The stamp is the proof that this phone approved those exact words. The function never sees the sign secret, so it cannot produce this stamp for a different person.

**Math.** The message `M_like` is this exact string:

```
localizable-like-v2
like
<eventId hex>
<peerUid>
<clientTime ms>
```

The sign secret is still `s = 3`. The public value is still `t = 22`. The public grid is still `A = 7`, the 4 by 4 spreadsheet from step 1, collapsed to the number 7 in the toy. `μ` is built the same way as step 2: hash the public key to 64 bytes, then hash that together with the two prefix bytes `0x00 0x00` and `M_like`, and keep 64 bytes. The mask is new. This example uses `y = 5`.

```
w = A·y = 7·5 = 35
high part of 35 = 3
c = H(3, M_like) = 3
z = y + c·s = 5 + 3·3 = 14
```

`H` is the challenge hash over `μ`. Changing the peer changes `M_like`, which changes `μ`, which changes `c`. The stamp the phone sends is the pair `(z, c) = (14, 3)`, plus the hint, 2,420 bytes in the real algorithm. The function never sees `s`, so it cannot build `z = y + c·s` for a different peer.

### 5. Call giveLike

The phone sends the peer id, the event id, the time, and the stamp. A man in the middle can change the peer in the request. The function rebuilds the same string from the arguments it received and checks the stamp under the enrolled sign key. A swapped peer makes a different string, so the stamp fails. A changed stamp fails the same way. A dropped call never arrives. The sender's screen does not say the wave went out.

Each rejection adds one to `refused.likes` on the sender's totals. The reason is a bad stamp, not enrolled, inbox full, a duplicate event id, or the usage cap. Inbox full and the usage cap are inbox rules. They are not log state. A dropped call never reaches the function, so `refused` stays still. The function writes the reason on the way out. The call still returns the error if that write fails.

**Math.** The function rebuilds `M_like` from the peer, the event id, and the time it received. It loads `t = 22` from the enrollment leaf and rebuilds `μ` from that public key and this message, the same two-byte prefix as step 2. It runs the stamp check on `(z, c) = (14, 3)`.

```
A·z − c·t = 7·14 − 3·22 = 98 − 66 = 32
```

The secret terms cancel, the same expansion as step 2, and what is left is the mask's `w` with a dent from the noise. The signer's `w` was `35`. The dent is `c·e = 3·1 = 3`. `35 − 3 = 32`. The tens digit of `35` is `3`. The tens digit of `32` is `3`. Hashing that digit with `M_like` returns `3`, which is the stored `c`. The call is accepted.

The clock check is a subtraction. The function rejects the call when the absolute difference between `clientTime` and the server clock is more than a few minutes.

A swapped peer means the function builds a different message, `M_bad`. The line `A·z − c·t` does not contain the message, so it still gives `32`, and the tens digit is still `3`. The hash of `3` with `M_bad` is not `3`, because `c = 3` was the hash of `3` with `M_like`. The function rejects the call.

A changed `z`, say `z = 16`, with the original `c = 3`:

```
A·z − c·t = 7·16 − 3·22 = 112 − 66 = 46
```

The tens digit is `4`. The hash of `4` with `M_like` is not `3`. The function rejects the call.

A dropped call never arrives. There is no `z` to check, and the screen does not say the wave was sent. Each rejection adds one to that reason's `refused.likes` counter. The addition is `count ← count + 1` inside its own commit, because there is no leaf to commit with.

### 6. Create both like copies

Inside one Firestore transaction with steps 7 and 8, the function creates two copies of the like leaf at the next `seq`. One lives at `users/{sender}/leaves/{eventId}`. The other lives at `users/{recipient}/leaves/{eventId}`. The leaf bytes are the same on both: the stamp, both scan-key tags, and a seal for each person. The sender's seal does not carry the sign public half. The recipient's seal does. The admin opening for that person sits on their copy, in the clear, so a wiped cache can be rebuilt while the leaf exists.

`create` fails if that event id is already there. The same transaction adds one to `appended.likes` on the sender's totals. The function adds one. It does not read the old number and write it back. The recipient's totals stay still for a like they received. A rolled-back transaction leaves the number where it was.

The operator is the man in the middle on these writes and can skip a copy. A skipped leaf means there is no wave, no matter what the cache says. The sender's inclusion proof fails when the recipient's tree does not contain the leaf's name.

#### If the leaf is never appended, can the sender tell? What if the man in the middle sends a fake log?

Step 3 sees a missing leaf when that read comes back empty, or holds a different sign key, or holds a different seal key. The phone refuses the account. A fake log hides the absence by answering the same read with a leaf that was never appended to the real log.

That fake leaf passes step 3 when it contains both keys this phone generated and this phone's stamp. The man in the middle already has all three from step 1. The stamp check meets, because the stamp really was made by this phone's sign key. The sender's screen follows the leaf it was shown. Step 3 compares the keys to the keys this phone generated. It does not, by itself, prove which log the leaf was read from.

The leaf still has to sit under a head the phone will keep.

A network attacker stamps that head with a key of their own. The log public half is pinned in the app, so the phone rejects the head. Their fake log stops there.

The operator holds the real log key, so a second history stamped by him gets past the pin. He can also serve an OpenTimestamps proof he wrote himself. The phone recomputes that proof from the SHA-512 root through the SHA-256 steps down to a Bitcoin transaction id, and asks the Bitcoin network whether that transaction is in a block. The fake log's root was never committed there. The proof fails. The phone drops the head, the enrollment leaf, and any copies that depended on them.

Until this phone has confirmed an anchor, the leaf stays pending and off the settled inbox. The real daily anchor commits a different root, and the fake enrollment is not in it. After one confirmed anchor, a second story that does not name that root, or that drops a leaf still inside its grace, is rejected.

The recipient runs the same Bitcoin check. A fake log shown to the sender and the real log shown to the recipient have to land on one root. The enrollment that existed only in the fake answer is gone.

**Math.** Three calculations land on the leaf bytes, plus one seal for each person. The same transaction does `appended.likes ← appended.likes + 1` on the sender only.

**Leaf name.** SHA-512 names the bytes. A leading `0x00` is hashed in front of the leaf so this name cannot be confused with a parent name from the tree in step 10. Both copies carry the same leaf bytes, so both get the same name.

```
like hash = SHA-512(0x00 || leaf bytes) = 40
```

`40` stands in for those 64 bytes. A like or withdraw copy is about 7 KB: a 5,512-byte leaf plus an admin opening of about 1,450 bytes. The stamp is 2,420 of those leaf bytes and is not copied into the seal.

**Tags.** Each person has a scan key, 32 random bytes in `users/{uid}/private/log`. The phone has its own. The function can read it. The tag is the first 8 bytes of HMAC-SHA256 of the event id under that scan key. HMAC is a hash with the secret mixed in. SHA-256 works on 64-byte blocks, so the 32-byte scan key is padded with 32 zero bytes. Two constant pads are used, each 64 bytes. The inner pad is the byte `0x36` repeated. The outer pad is the byte `0x5c` repeated. XOR combines them bit by bit: two equal bits become `0`, two different bits become `1`.

```
inner = SHA-256( (scan key XOR inner pad) || event id )
tag32 = SHA-256( (scan key XOR outer pad) || inner )
tag   = the first 8 bytes of tag32
```

The same scan key and the same event id always give the same 8 bytes. The two tags differ because the scan keys differ. The tag is not a stamp. It tells this phone that this event id belongs on its list. User ids stay out of the public leaf bytes.

**Recipient's seal.** The function looks up `t2 = 16`, built as `A2·s2 + e2` from the recipient's public grid `A2 = 5`. It draws a fresh secret `m = 5` and fresh noise `r = 2`, `e3 = 1`, `e4 = 2`.

```
u = A2·r + e3 = 5·2 + 1 = 11
v = t2·r + e4 + m = 16·2 + 2 + 5 = 39
```

`A2·r` is the same spreadsheet multiply as step 1, on the recipient's 2 by 2 grid. The toy collapses it to `5·2`. The leaf stores `u` and `v`. It does not store `m`. In the real seal those two values, compressed, are the 768-byte ciphertext, and `m` is 32 random bytes rather than the number 5.

The opening is then locked under a key derived from `m`. The recipient's opening is the sender's opening (kind, event id, ref, seq, at, exp, peer: 89 bytes) plus the sender's 1,312-byte sign public half. The sender's opening is the 89 bytes alone.

**How the recipient will get `m` back.** The recipient has `s2 = 3`. This open is written here because these are the bytes being stored. Step 14 is when the phone runs it.

```
v − s2·u = 39 − 3·11 = 6
```

Expand that line. `t2 = A2·s2 + e2`, so the big terms cancel, the same style of cancellation as the stamp:

```
v − s2·u = m + e2·r + e4 − s2·e3
         = 5 + 1·2 + 2 − 3·1
         = 6
```

`6` is `m` plus noise of `1`. The real rule rounds bit by bit on a clock of size `3329`. A `0` bit was sent near `0`. A `1` bit was sent near the middle, at `1665`, which is `round(q/2)`. After the subtraction, a result in `0..832` or `2497..3328` is read as `0` (1,665 residues), and a result in `833..2496` is read as `1` (1,664 residues). The noise has to stay inside that gap, which the ML-KEM-512 error sizes are chosen to do. The toy says the same thing with one number: `6` is the neighborhood of `5`, so the secret was `5`.

That recovered secret is not yet the AES key. Both sides hash it with the seal public key:

```
(K, coins) = SHA3-512(m || SHA3-256(the public seal key))
```

`K` is the first 32 bytes. That is the AES key. The other 32 bytes are the coins that were used to build `u` and `v`. The phone re-seals and checks that it gets the same ciphertext. If the ciphertext was altered, the rebuilt ciphertext does not match. The phone then throws `K` away and uses SHAKE256 of the spare seed `z` concatenated with the ciphertext, 32 bytes. AES fails under that substitute. The phone shows nothing either way. There is no separate "this box was tampered" result.

**Sender's seal.** A different fresh secret, `m = 8`, under `t2s = 26` and `A2s = 6`. Fresh noise `r = 1`, `e3 = 1`, `e4 = 3`.

```
u = A2s·r + e3 = 6·1 + 1 = 7
v = t2s·r + e4 + m = 26·1 + 3 + 8 = 37
```

The sender's open, for step 11, is `v − s2s·u = 37 − 4·7 = 9`, which is `m = 8` plus noise of `1`. The recipient's secret `s2 = 3` applied to this box gives `37 − 3·7 = 16`, which does not round back to `8`. On the wire, `sealForSender` is 873 bytes (89 + 768 + 16) and `sealForRecipient` is 2,185 bytes (89 + 1,312 + 768 + 16).

**AES-256-GCM.** `K` is 32 bytes. AES is a scrambled permutation of 16-byte blocks under that key. GCM turns `K` and a nonce into a keystream and XORs the keystream with the opening. XORing the keystream on a second time returns the opening.

The nonce is twelve bytes, all zero. Each seal draws a fresh `m` and therefore a fresh `K`, so this nonce is used once per key and is not stored. Reusing one `K` with those same twelve bytes would let two ciphertexts XOR down to the two openings. A library that picks a random nonce would store different bytes from this plan. The call passes the twelve zeros.

The 16-byte GCM tag is the check that `K` was right and that the ciphertext was not edited. AES under `K` produces a value `H` from a block of zeros. The ciphertext blocks are treated as a polynomial and evaluated at `H`. That evaluation is called GHASH. The length of the ciphertext is included. The result is masked with one more AES block under `K`, and that is the tag. On open, the phone recomputes the tag. One flipped bit changes it. A wrong `K` produces a wrong keystream and a wrong `H`.

The admin opening on each copy is the same fields in the clear, including `senderPub` and the 64-byte leaf name. It lets a wiped cache be rebuilt while the leaf exists. During the grace the operator can read this plaintext. The seal is the copy the two phones open.

The fake-log question above does not add a new equation. The attacker's copy of the real stamp still satisfies `A·z − c·t = 26` with `(z, c) = (10, 2)`, because that pair was made with `s`. The failure is later: a root other than the anchored one walks to a different Bitcoin transaction, which steps 30 and 31 compute.

### 7. Write the cache row

Same transaction. The recipient's `likeList` row and the sender's `sent` expiry are the cache of this leaf. Writing the row without the leaf is the split this design refuses. The phone does not draw a row that has no leaf.

**Math.** The `likeList` row is not an input to SHA-512, not part of `M_like`, and not part of the stamp `(z, c) = (14, 3)`. A row with no accepted leaf has no `z` to check. The fold, which is what the screen shows, is derived from the leaves: a wave is live when its leaf has no later withdraw and no later expire-like.

### 8. The recipient copy wakes the phone

Same transaction. The recipient's copy is the pointer. A new document at `users/{uid}/leaves/{eventId}` wakes that phone. It carries the event id, not a name and not a sentence. The operator can skip it. A copy is not shown until the leaf checks out. A missing recipient copy fails the sender's inclusion proof. Step 26 is the recipient reading their own copies.

**Math.** The wake is the document id, which is the event id. It is not a stamp, not a hash, and not a seal. There is no equation to check here. The check is step 14.

### 9. Return seq and leaf hash

The function tells the sender which `seq` was allocated and the 64-byte SHA-512 name of the leaf. A man in the middle can return the name of some other leaf. The sender does not treat this reply as success. Success is step 10.

**Math.** The reply is the counter `seq` and the name from step 6. In the toy that name is `40`. Those 64 bytes are a claim that `SHA-512(0x00 || leaf bytes)` equals `40`. The sender does not accept the claim from this reply. Step 10 is the comparison.

### 10. Read that leaf

The sender reads `users/{sender}/leaves/{eventId}` and names the bytes itself with SHA-512. The name has to equal the name from step 9. A man in the middle can serve a fake leaf whose name matches the fake reply from step 9. That pair is consistent with itself and still not the log under the head.

The sender also checks the inclusion proof: the short list of sibling names that places this leaf in the recipient's tree, and that tree under the head. The sender rebuilds its own root from its own leaves. The proof supplies the siblings the sender does not have.

The leaf stays pending until an anchored head covers its `seq`. Steps 27 through 31 are that check. Until then it stays off the settled inbox.

**Math.** The sender names the bytes itself.

```
SHA-512(0x00 || bytes read)  ?=  40
```

The leading `0x00` marks a leaf, as in step 6. Those 64 bytes also have to equal the reply from step 9. Matching the reply is not enough. The name `40` has to sit in the recipient's tree, under the head's root.

A tree folds many names into one name. A parent name is

```
SHA-512(0x01 || left || right)
```

The leading `0x01` marks a parent, so a parent cannot be presented as a leaf. The toy hash is "add the numbers, then wrap at 100". Wrap means a clock: when the sum reaches 100, subtract 100 and keep going. `118 − 100 = 18`.

The recipient's like leaf is named `40`, and the proof says its sibling is `25`.

```
recipient parent = (1 + 40 + 25) mod 100 = 66
```

`66` is the recipient's root in this toy. The sender's own root, from enrollment `10` and like `40`, is

```
(1 + 10 + 40) mod 100 = 51
```

The head's root is a second tree, over the person-roots rather than over the leaves:

```
head = (1 + 51 + 66) mod 100 = 118 − 100 = 18
```

The inclusion proof is the sibling list that lets the phone recompute this path without every leaf. Each real sibling is 64 bytes. The sender checks:

```
(1 + 40 + 25) mod 100 = 66
(1 + 66 + 51) mod 100 = 18
```

`18` has to be the root in the signed head. The whole toy:

```
head 18
├── sender 51
│   ├── enrollment 10
│   └── like 40
└── recipient 66
    ├── like 40
    └── other 25
```

Each parent is a leading `1` plus its two children, wrapped at 100. The sender does not download every leaf. The phone has `40`. It is given `25` and `51`. It computes `66`, then `18`.

```
head 18            recomputed, has to match the signed head
├── sender 51      sibling, handed over
└── recipient 66   recomputed from the line below
    ├── like 40    the name the phone hashed itself
    └── other 25   sibling, handed over
```

Order matters for real SHA-512, because `left || right` is a different input from `right || left`. The toy hides that, because addition gives the same sum either way. The proof says which side each sibling is on. The picture puts the sender on the left and the recipient on the right, and the like on the left of its sibling.

If a level has three or more names and the count is odd, the last name is hashed with a copy of itself so the pairing can continue. A tree that is already one single leaf stops. That leaf's name is the root. Step 34 is that case.

The sender also recomputes its own tag, the HMAC from step 6:

```
first 8 bytes of HMAC-SHA256(sender scan key, event id)  ?=  sender tag on the leaf
```

The scan key is mixed in with the inner pad `0x36` and the outer pad `0x5c`. A tag made under a different scan key does not match.

The leaf stays pending until an anchored head covers it. Pending means the Bitcoin comparison in steps 30 and 31 has not been made yet, so the leaf stays off the settled inbox.

### 11. The seal must name the signed peer

The sender opens their own seal with their seal secret and reads the opening. The opening has to name the peer they stamped at step 4. A leaf that names correctly but opens onto someone else is not this wave. The sender's own screen does not say the wave was sent until this passes, along with the read-back and the other person's tree.

**Math.** The sender opens with `s2s = 4`. The stored box is `u = 7`, `v = 37`, from step 6.

```
v − s2s·u = 37 − 4·7 = 9
```

`9` is the fresh secret `m = 8` plus the noise left after the grid terms cancel. The noise is `e2s·r + e4 − s2s·e3 = 2·1 + 3 − 4·1 = 1`. `8 + 1 = 9`. The phone rounds `9` back to `8`.

It hashes `m = 8` with the sender's seal public key, `SHA3-512` of `m` concatenated with `SHA3-256` of that public key, and takes the first 32 bytes as `K`. AES-256-GCM decrypts under `K` with the twelve zero nonce and recomputes the 16-byte tag. The tag matches. The opening's peer has to be the peer inside `M_like` from step 4.

Opening the recipient's box with the sender's secret does not yield an opening:

```
39 − 4·11 = −5
```

`−5` does not round to the recipient's `m = 5`. The re-seal check fails. The spare seal seed `z` from step 1 is hashed with the ciphertext to make a substitute key, AES fails under it, and the GCM tag does not match.

### 12. The recipient copy signals a new leaf

The recipient's listener on `users/{uid}/leaves` fires. This is the notification. The payload is the event id. A man in the middle can signal an event the recipient never received a real leaf for. The phone does not show a wave from the signal. It reads the leaf at step 14.

**Math.** The signal carries an event id. There is no stamp, no hash, and no seal on the signal itself. The phone reads the leaf at step 14 before it shows anything.

### 13. Data push with that event id

If the app process is dead, a data push carries the same event id so the phone wakes and runs the same handler. `announceLike` does not send "Someone waved at you". A man in the middle can add tray text or name an event with no leaf. The phone posts its own notice only after step 15. A bad event id produces no text.

**Math.** The push carries the same event id. Tray text is not a stamp, not a hash, and not a GCM tag. The phone posts its own notice only after step 15.

### 14. Recipient reads their copy

The recipient reads `users/{recipient}/leaves/{eventId}`. Four things have to agree.

The SHA-512 name of the bytes has to be the name the leaf claims. The scan-key tag has to match this phone's scan key, so the leaf is this phone's event. The seal has to open with this phone's seal secret, and the opening has to contain a sign public half. That public half has to be the one in the enrollment leaf in this log. A key found only inside the seal does not count. A key read from the user document does not count either. Then the stamp has to check under that enrolled public half, and the signed peer has to be this account.

A man in the middle can serve a fake leaf, or a sender public half they control. Anything that is not the enrolled key in this log fails, and step 16 shows nothing.

**Math.** Four equalities.

The leaf name, with the leading byte that marks a leaf:

```
SHA-512(0x00 || bytes read)  ?=  40
```

The tag, HMAC-SHA256 of the event id under this phone's scan key, first 8 bytes. The scan key is mixed in with the inner pad `0x36` and the outer pad `0x5c`, as in step 6.

```
first 8 bytes of HMAC-SHA256(recipient scan key, event id)  ?=  recipient tag
```

The seal. The recipient opens with `s2 = 3`. The box is `u = 11`, `v = 39`. Subtract the seal secret times `u` from `v`. The grid terms cancel and `m` remains, plus a little noise.

```
v − s2·u = 39 − 3·11 = 6
```

`6` rounds back to `m = 5`. Hashing `m` with the recipient's public seal value `t2 = 16` produces `K`, the first 32 bytes of that SHA3-512. AES-256-GCM opens under the twelve zero nonce, and the 16-byte tag matches. The opening contains a sign public value. In the toy that value is `t = 22`.

A key that appears only inside this opening does not count. The phone reads the enrollment leaf and compares.

```
t inside the opening  ?=  t in the enrollment leaf  ?=  22
```

The stamp. The enrolled `t = 22` is the public value. The public grid is `A = 7`. The message is `M_like`, with this account as the peer. `μ` is rebuilt from this public key and that message. The stamp is `(z, c) = (14, 3)`.

```
A·z − c·t = 7·14 − 3·22 = 98 − 66 = 32
```

The signer's `w` was `35`. The dent is `c·e = 3`. `35 − 3 = 32`. The tens digit of both is `3`. Hashing that digit with `M_like` returns `3`, which is `c`. The secret `s` cancelled inside the equation. The recipient's seal secret `s2` is not an input to this check.

The wave can count.

### 15. Show the wave

The leaf, the stamp, and the peer all check out. The phone folds the wave into the inbox and posts the local notice itself. This is the only path that puts a wave on screen.

**Math.** All four checks in step 14 came out equal. There is no fifth equation. The phone may show the wave.

### 16. Show nothing

The leaf is missing, the name does not match, the seal does not open, or the stamp is not the enrolled sign key for this peer. The phone drops the copy. There is no unverified row and no "could not verify" banner. A banner would still be a delivery.

**Math.** One of the equalities failed.

A wrong leaf name: the recomputed SHA-512 is not `40`.

A seal that does not round back to `m`. Opening the recipient's box with the wrong secret gives `39 − 4·11 = −5`, which does not round to `5`. The GCM tag fails.

A stamp whose high part does not hash to `c`. With `z = 16`:

```
7·16 − 3·22 = 46
```

The tens digit is `4`, and the hash of `4` with `M_like` is not `3`.

The phone shows nothing.

### 17. readLikes

The recipient may also load `likeList`. A man in the middle can put a wave in that cache that the log does not have. The cache is not drawn. A row with no accepted leaf stays off the screen. A live leaf the cache omitted is still shown, because the screen follows the fold.

**Math.** The cache row is not hashed into the leaf and is not inside `M_like`. A row with no accepted leaf has no `z` to check. The screen follows the leaves. A hide, the recipient suppressing a wave on their own phone, is stored on the device and at `users/{uid}/private/hidden/{eventId}`. It is not a leaf, so it has no SHA-512 name and no stamp. The cache row stays until a real withdraw or expiry.

### 18. withdrawLike

The sender stamps `withdraw` over the original event id and calls `withdrawLike`. The string is the version line, the word `withdraw`, that event id, and the phone's clock. A man in the middle can name a different event. The stamp names the event, so the function rejects the swap. The original like leaf stays until its grace ends. It is not edited and it is not deleted here.

**Math.** The message `M_withdraw` is a different string.

```
localizable-like-v2
withdraw
<original eventId hex>
<clientTime ms>
```

The sign secret is still `s = 3`. The public grid is still `A = 7`. The public value is still `t = 22`. `μ` is rebuilt from that public key and this message, with the same two prefix bytes as step 2. The mask is new. This example uses `y = 8`.

```
w = A·y = 7·8 = 56
high part of 56 = 5
c = H(5, M_withdraw) = 2
z = y + c·s = 8 + 2·3 = 14
```

The withdraw stamp is the pair `(z, c) = (14, 2)`. The like stamp was `(14, 3)`. The `z` values match. The stamp is the pair, not `z` alone. A different message produced a different challenge.

The function checks the pair against the message it rebuilds:

```
A·z − c·t = 7·14 − 2·22 = 98 − 44 = 54
```

The secret cancels, leaving `w` minus the noise dent. `w` was `56`. The dent is `c·e = 2`. `56 − 2 = 54`. The tens digit of both is `5`. Hashing that digit with `M_withdraw` returns `2`, which is `c`. The call is accepted.

Replaying the like pair `(14, 3)` against the withdraw message:

```
A·z − c·t = 7·14 − 3·22 = 32
```

The tens digit is `3`. The hash of `3` with `M_withdraw` is not `3`, because `c = 3` was the hash of `3` with `M_like`. The function rejects it.

A withdraw whose event id was swapped is a different `M_withdraw`. The hash at the end does not return the stored `c`, for the same reason the swapped peer failed in step 5.

### 19. Create both withdraw copies

Same transaction as steps 20 and 21. A new leaf points at the wave, one copy for each person. The wave copies stay through the grace. The operator can append a withdraw the sender never stamped. Step 23 rejects that, because the withdraw has to carry the sender's stamp under the enrolled sign key.

**Math.** The same three calculations as step 6, on the new leaf bytes.

```
withdraw hash = SHA-512(0x00 || withdraw leaf bytes) = 30
```

A new sender tag and a new recipient tag. Each is HMAC-SHA256 of this withdraw's event id under that person's scan key, first 8 bytes, with the same pads `0x36` and `0x5c`. The event id is new, so the tags are new, even though the scan keys are the same 32-byte secrets. That new event id is the document id and the HMAC input. It is not a line of `M_withdraw`.

A new recipient seal and a new sender seal. Each gets a fresh `m`, so each gets a fresh `u`, a fresh `v`, and a fresh AES key from `SHA3-512(m || SHA3-256(public seal key))`. The grid multiply, the cancellation down to `m` plus noise, and the GCM tag all run again. The original like leaf is not an input. It stays until its grace ends. Its name stays `40`, because a leaf is not edited. `appended.likes` stays where it is. A withdraw does not add one.

### 20. Delete the cache row

Same transaction. The recipient row and the sender's `sent` key are removed. The empty cache slot is the fold of "liked, then withdrawn". It is not a claim that the wave never existed. The story is the two leaves, and they stay through the grace.

**Math.** Removing the row does not remove `40` or `30` from the tree. The hashes do not change, because the leaf bytes did not change.

### 21. The withdraw copy wakes the recipient

Same transaction. The recipient's withdraw copy is the pointer, so they are told. The operator can omit it. The sender's inclusion proof then fails, because the recipient's tree does not contain the withdraw. Step 26 reads this phone's own leaves.

**Math.** Same wake as step 8, for the new event id. The wake does not prove the withdraw is signed. Step 23 does.

### 22. The listener signals the withdraw

The same listener as step 12 fires for the new copy. The phone does not guess that the wave was withdrawn because a row disappeared. It reads the new leaf.

**Math.** The phone reads the new leaf. A missing cache row is not a stamp. A row disappearing is not the check in step 23.

### 23. Read the withdraw leaf

The recipient reads their withdraw copy. It has to be a withdraw. It has to point at the wave they already accepted. The sender's enrolled sign key has to have stamped it. The seal has to open with this phone's seal secret, and the name and the tag have to match, the same four checks as step 14 on the new bytes.

An expiry is the same shape, stamped by the log key instead of the sender. The phone checks that stamp under the pinned public half, the one baked into the app. A device stamp does not pass as an expiry. A log-key stamp does not pass as a user's withdraw.

**Math.** The same four equalities as step 14, on the withdraw bytes.

```
SHA-512(0x00 || withdraw bytes)  ?=  30
```

The tag is HMAC-SHA256 under the recipient's scan key, first 8 bytes, compared with the tag on this leaf.

The seal opens with `s2 = 3`. Subtracting `s2·u` from `v` leaves that seal's `m` plus a little noise. Rounding recovers `m`. Hashing `m` with the recipient's seal public key produces `K`. The GCM tag has to match under the twelve zero nonce. The opening says the kind is `withdraw` and the reference is the wave already accepted.

The stamp uses the sender's enrolled public value `t = 22`, the public grid `A = 7`, and the pair `(14, 2)`:

```
A·z − c·t = 7·14 − 2·22 = 98 − 44 = 54
```

The signer's `w` was `56`. The dent is `2`. `56 − 2 = 54`. The tens digit of both is `5`. Hashing that digit with `M_withdraw` returns `2`, which is `c`. The withdraw counts.

An expiry uses the same stamp equation with the log key in place of the device key. The log public grid `AL` is the same kind of 4 by 4 spreadsheet as `A`, rebuilt from the log key's public seed. The toy value is `7`. The pinned public value is `tL = 36`, built as `AL·sL + eL = 7·5 + 1`. The phone does not have the log secret `sL = 5`, and the check does not need it. A toy expiry stamp, mask `y = 4`, message `M_expire`:

```
w = AL·y = 7·4 = 28
high part of 28 = 2
c = H(2, M_expire) = 2
z = y + c·sL = 4 + 2·5 = 14
```

The phone checks with the pinned value only:

```
AL·z − c·tL = 7·14 − 2·36 = 98 − 72 = 26
```

`w − c·eL = 28 − 2 = 26`. The tens digit of both is `2`. Hashing that digit with `M_expire` returns `2`. The expiry counts. A match is this same log-key stamp. The message names two like event ids. The device secret `s` is not an input.

A device stamp does not pass this check. Run the withdraw pair `(14, 2)` against `tL = 36` instead of `t = 22`:

```
7·14 − 2·36 = 98 − 72 = 26
```

The tens digit is `2`. The stored `c = 2` was the hash of tens digit `5` with `M_withdraw`, not the hash of tens digit `2`. On top of that, the real `μ` contains the public key, so a stamp built under `t = 22` has a different `μ` from a stamp built under `tL = 36`. The hash does not return the stored challenge. The phone rejects a user-key stamp offered as an expiry, and it rejects a log-key stamp offered as a user's withdraw.

### 24. Tell them the wave was withdrawn

The stamp checks out. The phone takes the wave out of the live inbox and posts its own notice. The original like leaf remains through the grace, so the person can still show that the wave was recorded and then withdrawn. Step 32 is that window. Step 33 is the end of it.

**Math.** The four equalities in step 23 held. The original like leaf is still in the tree. Its name is still `40`.

### 25. Show nothing on a bad withdraw

The leaf is missing or the sender did not stamp it. The phone does not treat the wave as withdrawn. A forged withdraw cannot clear a real wave.

**Math.** The stamp check failed, or the leaf name failed, or the seal did not round back to `m`, or the tag did not match. A `z` built without the sender's `s` does not produce the high part that hashes to `c`. The wave stays. Its name stays `40`.

### 26. On open, read this phone's leaves

Each time the app opens, the phone reads the new documents in its own leaf list, `users/{uid}/leaves`. It does not read anyone else's leaves. It rebuilds its own root from the SHA-512 names and keeps them when an inclusion proof puts that root under the head's root. It stores those names. Leaves already accepted stay on the phone, so a later check reads the head and the copies it does not have yet.

A man in the middle can omit a copy. Hiding one of this phone's in-grace leaves produces a rebuilt root that is not under the head. Steps 30, 31, and 36 reject that head. The sender's inclusion proof fails on its own when the other person's tree omits the leaf. A `seq` whose grace has ended is absent on purpose. The person does not decide to audit. The phone does it. The same open reads totals and runs the second check.

**Math.** The phone names each of its own leaves again. SHA-512, leading byte `0x00` on a leaf:

```
enrollment  SHA-512(0x00 || bytes) = 10
like        SHA-512(0x00 || bytes) = 40
withdraw    SHA-512(0x00 || bytes) = 30
```

It pairs them in `seq` order. A parent is the toy sum with a leading `1`, wrapped at 100. Three names is an odd count, so the last name is hashed with a copy of itself. A one-leaf tree does not do that. This tree has three leaves, so the rule applies.

```
(1 + 10 + 40) mod 100 = 51
(1 + 30 + 30) mod 100 = 61
root = (1 + 51 + 61) mod 100 = 113 − 100 = 13
```

The real parent is `SHA-512(0x01 || left || right)`, 64 bytes, and the proof says which side the sibling is on.

```
root 13
├── 51
│   ├── enrollment 10
│   └── like 40
└── 61
    ├── withdraw 30
    └── 30 again
```

The bottom-right `30` is not a second withdraw leaf. The level had three names, which is odd, so the last name is paired with a copy of itself. `1 + 30 + 30 = 61`. The copy is not stored.

The inclusion proof then places this phone's root `13` under the head's root. That is the second tree from step 10: person-roots paired up to the head, siblings supplied because this phone does not have anyone else's leaves. The phone stores the leaf names it accepted.

A missing in-grace leaf removes an input. Drop the like name `40` and the parent is no longer `51`, so the root is no longer `13`.

```
root 41
├── enrollment 10
└── withdraw 30
```

The head was built from root `13`. `1 + 10 + 30 = 41`. `41` is not `13`. A root that is not under the head is rejected. A leaf whose grace has ended is absent on purpose. Its name is not one of the inputs the phone still expects.

The same open compares totals at `users/{uid}/counters/logTotals`. The document is not a leaf and is not under the root. For likes, and again for matches:

```
appended = settled + pending + rejected + unread
```

Settled: the leaf passed the checks and an anchor this phone confirmed covers it. Pending: the phone has the leaf, and an anchor this phone confirmed does not cover it yet. Rejected: the phone dropped it, on the name, the seal, the stamp, the inclusion proof, or an anchor that omitted it. Unread: `appended` minus those three. A gap is an alarm. The numbers do not show a wave or hide one.

While the copies are still inside grace, recount the like copies on this account whose admin opening carries a `senderPub` equal to the sign key in this account's enrollment leaf. Received likes have the other person's `senderPub` and stay out of this sum.

```
those copies + closed.likes = appended.likes
```

Matches use the same comparison on both accounts: match copies still present plus `closed.matches` equals `appended.matches`. Past one day, plus the wait for the Bitcoin transaction to sit in a block, since the last anchor this phone confirmed, is a second alarm. The operator can write the totals document. A forged total raises the alarm and does not settle a wave.

### 27. Daily anchor of the head root

A head is published every few minutes, or every hundred leaves, and again when a grace ends and a new chapter starts. The log key stamps it. A signed head in Firebase is not publication.

Once a day the function gives OpenTimestamps the newest head's 64-byte SHA-512 root. The proof from that root to a Bitcoin transaction is a list of SHA-256 steps. The phone will recompute those steps. This daily proof is the publication. This design does not put each wave in its own Bitcoin block.

**Math.** The head's root is the name at the top of the person-root tree. In the toy, sender root `51` and recipient root `66`:

```
head root = (1 + 51 + 66) mod 100 = 118 − 100 = 18
```

```
head 18
├── sender 51
└── recipient 66
```

The leaves under `51` and `66` are the step 10 picture. The log key stamps the head. The public grid `AL` is the log key's 4 by 4 spreadsheet, toy value `7`. The pinned public value is `tL = 36`. The secret `sL = 5` stays in Cloud KMS. The algorithm is `PQ_SIGN_ML_DSA_44`. When the head is too large for KMS to hash itself, the function uses `PQ_SIGN_ML_DSA_44_EXTERNAL_MU` and sends only `μ`.

Both sides build `μ` the same way as step 2. Hash the pinned public key to 64 bytes, put the two bytes `0x00 0x00` in front of the head bytes, and hash that to 64 bytes. The function sends those 64 bytes to KMS. The phone rebuilds `μ` from the head bytes it read. A stamp over a `μ` the phone did not rebuild fails, because the challenge hash is taken over that `μ`. The toy treats the result as the message `M_head`.

One stamp under `sL`, mask `y = 9`:

```
w = AL·y = 7·9 = 63
high part of 63 = 6
c = H(6, M_head) = 3
z = 9 + 3·5 = 24
```

Check, public values only. The secret cancels. Left over is `w` minus the noise dent:

```
AL·z − c·tL = 7·24 − 3·36 = 168 − 108 = 60
```

`63 − 3·1 = 60`. The tens digit of both is `6`. Hashing that digit with `M_head` returns `3`, which is `c`. The head's stamp passes.

OpenTimestamps then carries the root `18` to a Bitcoin transaction by a list of SHA-256 steps. SHA-256 returns 32 bytes, because Bitcoin already uses SHA-256. Each step sticks the current value to the front or the back of some bytes supplied in the proof, then hashes. The toy uses addition and the clock of 100 so the walk is visible:

```
stick 7 on the front: (7 + 18) mod 100 = 25
stick 11 on the back: (25 + 11) mod 100 = 36
```

`36` is the toy transaction id. The phone recomputes every step from the proof. The steps are not a fixed formula in the app. Step 30 checks that this transaction sits in a real block.

### 28. Sender fetches the head and the timestamp proof

The sender downloads the head and the OpenTimestamps proof from the project. A man in the middle can serve a second history stamped by the real log key, plus a fake proof. The pin makes the phone reject a head stamped by any other key. It does not stop the operator, who holds the log key. The proof is not trusted because the project served it. Step 30 is the check.

**Math.** The download is the head, its stamp `(z, c) = (24, 3)`, and the list of SHA-256 steps. The stamp check is the one in step 27, against the pinned `tL = 36`:

```
AL·z − c·tL = 7·24 − 3·36 = 60
```

The tens digit is `6`, and the hash of `6` with the rebuilt `μ` returns `3`. A second history stamped by the real log key passes that stamp check. The log secret can sign as many heads as the operator wants. The Bitcoin walk separates them, because a different root walks to a different transaction id.

### 29. Recipient fetches the same head and proof

The recipient does the same fetch. If the two phones accepted different heads from the project, steps 30 and 31 pull them back to the one root Bitcoin committed. A split view fails there, not here.

**Math.** The same download and the same stamp check against `tL = 36`. Two phones that accept different heads still have to land on one transaction id in steps 30 and 31. If the roots differ, the walks

```
(7 + root) mod 100, then add 11
```

end at different ids. Only one of those ids is the transaction in the block.

### 30. Sender confirms the transaction is in a block

The sender starts from the SHA-512 root, recomputes the OpenTimestamps SHA-256 steps, gets a Bitcoin transaction id, and asks the Bitcoin network whether that transaction is in a block. The block header comes from the Bitcoin network. A man in the middle on the header source can bless a fake root, which is why Firebase is not the source of the header.

The phone checks the work in the header. A header is 80 bytes. Hashing it twice with SHA-256 has to land on a number smaller than the target for that height. Later headers have to name the header before them. Several headers have to sit on top, so a one-block race is ignored.

A later head in the same chapter has to keep every leaf this phone already accepted. Every later head names the last anchored root this phone confirmed. The first anchor has no earlier root to name. The phone stores the name of every leaf from its own list that it accepts. A `seq` the anchor does not cover stays pending and off the settled inbox.

**Math.** The sender starts from the root it hashed itself, `18`, and applies each SHA-256 step from the proof.

```
(7 + 18) = 25
(25 + 11) = 36
```

`36` is the transaction id. The sender asks the Bitcoin network for the block header that contains that transaction.

A header is 80 bytes: a version (4 bytes), the previous header's hash (32), the Merkle root of the transactions in the block (32), the time (4), the target written in a compact form (4), and a nonce (4). The phone hashes those 80 bytes with SHA-256, then hashes that result with SHA-256 again. It reads the result as a number. The number has to be smaller than the target for that height. In the toy the double hash is `4` and the target is `10`. `4 < 10`, so the work checks out.

The phone does not search for the nonce. It checks that the hash already found is that small. Changing the app's root changes the transaction id from `36` to something else. That other transaction is not in this header. The next header stores this header's double hash in its previous-hash field. Change this header and the next header no longer points at it. The phone checks that chain, and that several headers sit on top.

Then two comparisons against what this phone stored. This head names the last anchored root the phone already confirmed. The first anchor has no earlier root to name. Every in-grace leaf name the phone stored is still in its tree. In the toy those names include `10` and `40` while the like is inside its grace.

A fake root `19` walks the same proof to a different id:

```
(7 + 19) = 26
(26 + 11) = 37
```

Transaction `37` is not the transaction whose header hashes to `4`. The phone rejects the head. A `seq` the anchor does not cover stays pending and off the settled inbox.

### 31. Recipient confirms the same block

The recipient runs the same Bitcoin check. Both phones are now looking at one root. A rewritten log is a different Bitcoin transaction, and neither phone follows it. After a reinstall, a phone with no saved root takes the head Bitcoin currently commits to, which is the current chapter. It cannot see leaves whose grace already ended. Those bytes are gone, and a SHA-512 name cannot be turned back into a leaf.

**Math.** The same walk. Both phones start from the root `18`, apply the same SHA-256 steps, and get transaction `36` and header hash `4`. `4 < 10`, and later headers name the one before them.

A second history stamped by the log key has a different root, so its steps end at a different transaction id. Neither phone follows that id unless it is the transaction in the chain of headers. After a reinstall, a phone with no saved root takes the head Bitcoin currently commits to. SHA-512 does not run backwards, so a deleted leaf cannot be rebuilt from its name.

### 32. The grace holds both leaves

The withdraw takes the wave off the screen. The like leaf and the withdraw leaf stay for 48 hours after that. That is their grace. Through those 48 hours the person can still show that the wave was recorded and then withdrawn.

**Math.** For 48 hours after the withdraw, both names stay inputs to the tree.

```
like hash     = 40
withdraw hash = 30
```

The bytes do not change, so the SHA-512 names do not change. Rebuilding the root the way step 26 does still produces `13`. Grace is 48 hours after the last dependent has left the screen. A match keeps the two wave leaves it names, so the longest case is about five days from the first wave. The enrollment leaf stays through that same window, because the wave depends on the key leaf that named its sign key.

### 33. Delete the leaves when the grace ends

The function deletes both copies of the like and both copies of the withdraw. This is the scheduled delete. The same delete adds one to `closed.likes` on the sender's totals for that like, and one to `closed.matches` on each account when a match's copies are deleted. The delete of a withdraw copy does not add a second time. A check of those leaves is no longer possible. The screen already lost the row when the withdraw was accepted. Deleting a leaf that is still inside its grace is not this step. Step 36 rejects that head. An event id can be created again after that delete.

**Math.** The function deletes the copies. `40` and `30` are no longer inputs to the next tree. The counter update is one addition: `closed.likes ← closed.likes + 1` on the sender, in this delete. The withdraw copy's deletion does not add again.

The age check on a new leaf is a subtraction. The phone rejects a leaf whose signed `clientTime` is older than about five days, measured from the server's `at`. A leaf inside that window still has to pass the stamp check.

### 34. Publish the next epoch

The function builds each person's new tree from the leaves that remain, in `seq` order, with the same bytes. The new head names the last anchored root in `prevRoot` and lists the seqs it removed. Inside a chapter a person's later tree only adds leaves. This head starts a new chapter, so it does not carry a consistency proof to the old tree. A leaf whose grace has ended may be absent. A leaf of theirs still inside its grace has to be present.

**Math.** A parent is still `SHA-512(0x01 || left || right)`. Surviving leaves keep the names from step 26.

If the like and the withdraw are gone and the enrollment leaf remains, the tree has one leaf. A one-leaf tree stops. Hashing that lone leaf with a copy of itself is not the rule. The root is the leaf's name.

```
enrollment 10
```

There is no parent above it. `new root = 10`.

The new head stores two roots. `prevRoot` is the previous anchored root, `18`. The head's own root is `10`. `prevRoot` is a field on the head. It is not a parent of `10`, and the two are not hashed together.

```
new head
├── root = 10         the one-leaf tree above
└── prevRoot = 18     the old head, stored beside it
```

The log key stamps this head with the equation from step 27, on a new `μ` built from these head bytes. The public grid is `AL`, the public value is the pinned `tL = 36`, and the check is still `AL·z − c·tL`. The high part of that result has to hash back to `c`. The pair `(z, c)` is new because the message is new.

A tree that drops the like while its grace is still open, keeping enrollment `10` and withdraw `30`:

```
root 41
├── enrollment 10
└── withdraw 30

like 40 is not here
```

`1 + 10 + 30 = 41`. `41` is a normal root. The log key can stamp it. The phone's acceptance rule is step 36, and it uses the stored names, not the signature alone.

### 35. Anchor the new epoch

The next daily anchor commits the new chapter's SHA-512 root into a new Bitcoin transaction. Leaves appended after that stamp stay pending until the following stamp. The new transaction is the publication of this chapter. The phone accepts it because the head names the root it already confirmed.

**Math.** The same OpenTimestamps walk as step 27, on the new root `10`. Each step is SHA-256 of the current value stuck to the front or the back of the proof bytes. The toy:

```
(7 + 10) mod 100 = 17
(17 + 11) mod 100 = 28
```

Transaction `28` is a different transaction from `36`. It commits to `10`, not to `18`. Leaves written after this stamp are not inputs to `10`. Their names are absent, so they stay pending until the next stamp.

### 36. Sender accepts the epoch

The sender compares their own tree with the names stored at step 30. This check is on the anchored head from step 35. A signed Firebase head that Bitcoin has not confirmed stays pending.

`prevRoot` has to be the root this phone confirmed. Every stored name whose grace is still open has to be in this phone's tree with the same bytes. Every removed `seq` has to be one whose grace this phone agrees has ended. A tree that drops one of this phone's in-grace leaves, or that names a different root, is rejected. The like and the withdraw from this diagram are past their grace, so their absence is expected.

**Math.** This check runs on the anchored head from step 35, after the SHA-256 walk has landed on transaction `28` and the header's double hash is under the target (`4 < 10` in the toy).

```
prevRoot  ?=  18
```

Every stored name whose grace is still open has to appear with the same bytes. Every removed seq has to be one whose grace this phone already counts as ended.

In this diagram the like and the withdraw are past their grace, so the absence of `40` and `30` is expected. The new root is the remaining enrollment name, `10`. The sender accepts it.

A tree that drops the enrollment name `10` while a wave still depends on it rebuilds some other root. The stored name `10` is missing and its grace is open. The sender rejects the head even when the log key's stamp over `tL` is valid, and even when Bitcoin has a header for that other root. The stamp says the operator approved the head. The stored names say a leaf is missing. Both have to hold.

A tree that names a different previous root, `prevRoot = 19`, fails the comparison with the saved `18`.

### 37. Recipient accepts the same epoch

The recipient runs the same comparison on their own leaves. Both phones follow the new chapter only when it names the root they already confirmed and still includes every leaf of theirs inside its grace. A leaf whose grace has ended may be absent. A phone that never saw a leaf before it was deleted cannot tell that it was left out.

**Math.** The same comparisons, on the recipient's own leaves and the recipient's own stored names.

The recipient's `prevRoot` also has to equal `18`, the root both phones confirmed when the SHA-256 walk ended at transaction `36` and the header work checked out. A leaf of theirs still inside its grace has to be present with the same SHA-512 name. A leaf whose grace has ended may be absent.

A phone that never saw a leaf before it was deleted cannot tell that it was left out. SHA-512 does not run backwards. There is no equality to check if the phone never stored the name.

## Rotation

Rotation is the same stamp, outside the 37 arrows. The phone generates a new sign pair and a new seal pair, the same expansions as step 1, and the previous sign secret stamps this string:

```
localizable-like-v2
rotate
<eventId hex>
<new sign public key hex>
<new seal public key hex>
<clientTime ms>
```

The function accepts at most three `rotate` leaves for that account in a UTC day. The first enrollment does not count. Old waves still name the sign key that stamped them. The phone keeps every prior seal seed, because a seal closed to a retired public half opens only with that seed. The previous sign seed can be dropped after the rotate leaf is accepted, because checking an old stamp needs the public half.

A toy rotation under the old secret `s = 3`, mask `y = 6`:

```
w = A·y = 7·6 = 42
high part of 42 = 4
c = 1
z = y + c·s = 6 + 1·3 = 9
A·z − c·t = 7·9 − 1·22 = 63 − 22 = 41
```

`w − c·e = 42 − 1 = 41`. The tens digit of both is `4`. Hashing that digit with the rotate message returns `1`, which is `c`. The operator does not hold `s`, so the operator cannot produce this pair.
