## Recommended Videos

I have only watched the first one. It was good.

1. Stamp and seal together. How Lattice-Based Encryption Actually Works (https://www.youtube.com/watch?v=GT8kt06ETQI) (Another Roof, 40 minutes). Lattices start at 6:13, the seal math (Kyber, which is ML-KEM) at 21:03, and the stamp math (Dilithium, which is ML-DSA) at 32:53. This is the one to watch first.

2. The stamp check. Dilithium Signatures (ML-DSA) (https://www.youtube.com/watch?v=JvqUS8Ai87g) (Cryptography 101, 9 minutes). This is the line A·z − c·t, the high digits, and the hash that has to come back as c. The same check with a small toy, then the real scheme, is V3a (https://www.youtube.com/watch?v=DCtwD_mN680) and V3b (https://www.youtube.com/watch?v=OjwIHloFyOY) in Alfred Menezes's course. Those are classroom lectures.

3. The seal open. Kyber-PKE (simplified) (https://www.youtube.com/watch?v=nlGjqGdkmfI) (Menezes, V2a). This is u and v, then v − s·u rounded back to the secret m. V2d (https://www.youtube.com/watch?v=srCXNBWsCkA) is the step that turns that secret into the 32-byte AES key.

4. The hash. SHA: Secure Hashing Algorithm (https://www.youtube.com/watch?v=DMtFhACPnTY) (Computerphile, 10 minutes) is the idea: same bytes in, same short name out, one changed byte, a different name. How Does SHA-256 Work? (https://www.youtube.com/watch?v=f9EbD6iY9zI) (learnmeabitcoin, 23 minutes) does one hash by hand. SHA-512, which names each leaf, is that same recipe with a 64-byte result. The Bitcoin path uses SHA-256.

5. The tree. The Blockchain & Bitcoin (https://www.youtube.com/watch?v=qcuc3rgwZAE) (Computerphile), from 4:21. Pairwise hashing up to one root, and checking a leaf with the sibling hashes. At 6:46 the drawing pairs the last leaf with the wrong sibling. An odd leaf is hashed with a copy of itself.

6. The scan-key tag. Securing Stream Ciphers (HMAC) (https://www.youtube.com/watch?v=wlSG3pEiQdc) (Computerphile, 9 minutes). A hash that also takes a secret, which is what turns the event id into those 8 tag bytes.

7. The opening cipher. AES Explained (https://www.youtube.com/watch?v=O4xNJsjtN6E) (Computerphile, 14 minutes). The seal uses that cipher with the recovered 32-byte key. The 16-byte tag is the check that the key was right.

8. The Bitcoin anchor. But how does bitcoin actually work? (https://www.youtube.com/watch?v=bBC-nXj3Ng4) (3Blue1Brown). The part that matters is the header hash having to land under a target. The phone recomputes the SHA-256 steps from the root to a transaction, then checks that this header work is real.