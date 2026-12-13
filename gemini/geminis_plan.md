all notes that start with [?] are not original output. I wrote them after asking gemini for more detail. 

This is based off of the original plan in the grok folder. The original document includes a sequence diagram that I recommend checking out. 

# Quantum-Safe Likes and Matches (`v = 2`) — Complete Walkthrough

This guide walks through the entire system from start to finish in numbered steps. Every step is split into two parts:

* **Plain English:** What is happening conceptually and why it protects your users.

* **Technical & Math Details:** The exact post-quantum algorithms, byte layouts, hashes, and equations executing under the hood (as handled by FIPS-faithful libraries and your protocol code).

## Quick Reference: Core Building Blocks

* **Signing (`ML-DSA-44` / FIPS 204):** NIST Category 2 post-quantum digital signatures. Uses a 32-byte private seed $\xi$, a **1,312-byte** public key, and a **2,420-byte** signature over the polynomial ring $R_q = \mathbb{Z}_q[X]/(X^{256}+1)$ with prime modulus $q = 8380417$.

* **Encrypted Envelopes (`ML-KEM-512` / FIPS 203 + `AES-256-GCM`):** NIST Category 1 post-quantum key encapsulation paired with symmetric authenticated encryption. Uses a 64-byte private seed pair $(d, z)$, an **800-byte** public key, a **768-byte** KEM ciphertext over $R_q = \mathbb{Z}_q[X]/(X^{256}+1)$ with $q = 3329$, and a **16-byte** AES-GCM tag (with a 12-byte all-zero nonce since every shared secret is single-use).

* **Tree & Leaf Fingerprints (`SHA-512`):** Produces 64-byte hashes (`0x00 || leaf_bytes` for leaves; `0x01 || left || right` for internal Merkle nodes), providing $2^{171}$ collision resistance against Grover's quantum search algorithm.

* **Daily Public Witness (`OpenTimestamps` + Bitcoin):** Bridges the 64-byte `SHA-512` Merkle root into a Bitcoin transaction via `SHA-256` steps. Phones verify block headers against the Bitcoin network directly (not Firebase).

## Phase A: Account Key Setup (Enrollment)

### Step 1: Generate Two Keypairs on the Phone

* **Plain English:**

  When setting up an account, the user's phone generates two separate pairs of keys locally—nothing secret ever touches your servers. The **Sign Key** acts like an unforgeable wax seal for signing likes and withdraws. The **Seal Key** acts like a padlock that lets others lock private details into digital envelopes that only this phone can unlock. Because iOS and Android security chips don't natively support these brand-new quantum algorithms yet, the phone encrypts ("wraps") both secret seeds using a non-exportable hardware key built into the device.

* **Technical & Math Details:**

  The phone draws uniform random bytes from its platform CSPRNG and runs two FIPS key-generation routines locally (via a FIPS-faithful PQC library):

  1. **Signing Keypair (`ML-DSA-44`, FIPS 204 Algorithm 6):**

     * Draw uniform random seed $\xi \in \{0,1\}^{256}$ (32 bytes).
        * [?] a sequence of 256 bits

     * Expand $\xi$ appended with the two single-byte parameter-set dimensions $(k, \ell) = (\texttt{0x04}, \texttt{0x04})$ for ML-DSA-44 into 128 output bytes ($32 + 64 + 32$):
       
       $$
       (\rho, \rho', K) = \text{SHAKE256}\big(\xi \parallel \texttt{0x04} \parallel \texttt{0x04},\, 128\big)
       $$

        * [?] The dimensions (k, \ell) are the size of the polynomial set used for ML-DSA-44. This is the weakest versionof ML-DSA. Stronger version use more parameters. They dimensions are appended onto the SHAKE256 to ensure that using the same $\xi$ for a different parameter set does not produce the same expanded bytes.

        * [?] The SHAKE256 function is an extendable output function (XOF). Here it extends to 128 bytes 

        * [?] The SHAKE256 output is extended into 3 parts $(\rho, \rho', K)$ of size 32, 64, and 32. $\rho$ is used to generate the public matrix of polynomials. $\rho'$ is used to sample the small secret polynomials. $K$ is used during signing to help derive per-signiture randomness. 

     * Sample public polynomial matrix $\mathbf{A} \in R_q^{4 \times 4}$ from $\rho$ via `SHAKE128` ($q = 8380417$).

        * [?] A is a 4x4 matrix of 256 term polynomials where each coefficient is a number between 0 and 8380416 that wraps around the modulo q = 8380417. The coefficients generated via SHAKE 128 can be bigger than the modulo, and if they are they are thrown away and regenerated. That is not where the wrapping happens. Instead, the wrapping happens later when doing algebra with the polynomials. 
        
        * [?] They can't be wrapped during generation because the output of SHAKE128 does not divide evenly by 8380417, meaning that some numbers between 0 and 8380416 would be slighlty more likely than the others. This weakens security. 

        * [?] SHAKE128 is used to generate the matrix because using SHAKE256 would take a bit longer. Also, using this deterministic function allows the same grid to be built on the peer's phone, shinking the file sent to the 32 byte seed. 

        * [?] This 4x4 matrix of 256 term poynomials can actually be thought of as a 1024x1024 matrix where each polynomial term is an element. These are the basis vectors of a 1024 dimensional space that is used for lattice based cryptography. Under the hood, SHAKE128 takes the seed, appends the coordinate of the polynomial from the 4x4 matrix, and generates an output for each polynomial. To find the first coefficient, take the first 3 bytes, drop a bit to keep the value between 0 and 8,388,607, check if it is under 8,380,417, and keep if ture. This repeates for every coefficient. Watch [video 1](#recommended-videos) for a great example of lattice based cryptography.

     * Sample small secret polynomial vectors $\mathbf{s}_1, \mathbf{s}_2$ with coefficients in $[-\eta, \eta]$ ($\eta = 2$) from $\rho'$ via `SHAKE256`.
        
        * [?] $\mathbf{s}_1, \mathbf{s}_2$ are the secret key and the error term (see [video 1](#recommended-videos)). They each have 4 polynomials. 

        * [?] $[-\eta, \eta]$ ($\eta = 2$) means that every coefficient can only be from the set [-2, -1, 0, 1, 2]. The values need to be small because of later steps. 

        * [?] The keys are generated by first taking $\rho'$, appending the polynomial count ([0, 1, 2, 3] for $\mathbf{s}_1$ and [4, 5, 6, 7] for $\mathbf{s}_2$), and passing it to SHAKE256. This means there are 8 outputs for the 8 256 term polynomials. Each coefficient is produced by going 4 bits at a time down an output (a number between 0 and 15). To change it to one of the five values between -2 and 2, the value of the 4 bits is taken modulo 5 and subtracted from 2 (2 - value % 5). If the four bits equal 15, it is thrown away and retried with the next four, because 15 is the 16th value since 0 is the first value possible. There are unlimited retries since the stream from SHAKE256 can keep going (I thought it defaulted to a 256 byte output at first). 

        * [?] Why do the coefficients of $\mathbf{s}_1, \mathbf{s}_2$ need to be small? They are used to calculate the value of the public key t: $\mathbf{t} = \mathbf{A}\mathbf{s}_1 + \mathbf{s}_2$ The error term nudges the point $\mathbf{A}\mathbf{s}_1$ slightly off the lattice grid so that the secret can't be discovered if the attackers take the inverse of the public lattice polynomials and multiplies by the public key. It should only nudge them slightly to avoid overwhelming a rounding step that lets the receiver of the message check the signature. (see [video 1](#recommended-videos))

     * Compute $\mathbf{t} = \mathbf{A}\mathbf{s}_1 + \mathbf{s}_2 \pmod q$ and  decompose into high/low bits $\mathbf{t} = \mathbf{t}_1 \cdot 2^d + \mathbf{t}_0$ ($d = 13$).
     
        * [?] When computing $\mathbf{t}$, $\pmod q$ takes every coefficient modulo q to keep everything between 0 and 8,380,416, meaning t stays 2944 bytes. This also hides any very large numbers that could clue in attackers to the secret. Also, the fact that $q - 1 = 8,380,416 = 2^{13} \cdot 1023$ is divisible by $512$ allows the phone to use the Number Theoretic Transform for super fast polynomial multiplication. 

        * [?] The size of t before decomposing is 1024 * 23 = 23,552 bits = 2,944 bytes. To decompose, divide the 23 bit coefficient by 2^13 which is 8192. Now $\mathbf{t} = \mathbf{t}_1 \cdot 2^{13} + \mathbf{t}_0$ which is 1024 *10 bits = 1280 bytes. The bottom 13 bits of t_0 stay on the phone and are used later to give the peer a hint on whether it caused a rounding error or not. t_0 never goes over the network. This is purely a compression trick as the hint leaks t_0 anyway. 

     * **Outputs:** Private seed $\xi$ (32 bytes, wrapped by platform keystore) and public key $\text{pk}_{\text{sign}}$ (1,312 bytes, encoding $\rho$ and $\mathbf{t}_1$).

  2. **Sealing Keypair (`ML-KEM-512`, FIPS 203):**

     * Draw two uniform random seeds $d \in \{0,1\}^{256}$ and $z \in \{0,1\}^{256}$ (64 bytes total).

        * [?] Two sequences of 256 bits

     * Hash $d$ appended with the single byte $k = \texttt{0x02}$ (rank $k=2$ for ML-KEM-512):
       

       $$
       (\rho, \sigma) = \text{SHA3-512}\big(d \parallel \texttt{0x02}\big)
       $$

       * [?] SHA3-512 outbputs 64 bytes, which is split into evenly into $(\rho, \sigma)$. 0x02 designates this a square 2x2 matrix and keeps other classes of ML-KEM from outputing the same 64 byte seed when using the same input d.

     * Generate $2 \times 2$ polynomial matrix $\mathbf{A}$ modulo $q = 3329$ from $\rho$ via `SHAKE128`, and sample small secret vectors $\mathbf{s}, \mathbf{e}$ from a centered binomial distribution ($\eta_1 = 3$) via `SHAKE256` on $\sigma$.

       * [?] modulo $q = 3329$ keeps the output under 12 bits. Shake128 generates the coefficient the same way it does in the previous steps. For each coordinate of the 2x2 polynomial matrix, a coordinate is appended to $\rho$, and it is passed into SHAKE128. 3 bytes are pulled at a time, which is split into two 12 bit numbers. If a value is under 3329 it is kept. Each number that is kept is the new coefficient. It is not kept otherwise, which avoids wrapping around 3329 and causing modulo bias. Repeat for all 256 coefficients, for all coordinates. 

       * [?] The two secret vectors are the secret key and the error term for the Learning with Errors problem. A centered binomial distribution clusters the errors around 0 to avoid rounding errors when the peer decrypts. 
       
       * [?] Each secret vector is of shape 2x1, meaning there are four polynomials. For each polynomial, append a 1 byte counter to $\sigma$ (0, 1 for s, and 2, 3 for e) and compute SHAKE256 to get 192 bytes per polynomial. To get a coefficient, take 6 bits and split it into two three bit groups a and b. Subtract the number of 1s in b fom the number of 1s in a to get the coefficient. This generates values between -3 and 3 where -1, 0, 1 are most likely. 

     * Compute $\mathbf{t} = \mathbf{A}\mathbf{s} + \mathbf{e} \pmod q$.

       * [?] This is the same as the ML-DSA-44 step. The public key t is generated by multiplying the public polynomial matrix A by the secret vector, then adding an error term. t can be sent to the peer without attackers using the inverse of A to find the secret. Later, the peer uses t to encrypt a message.

       * [?] z is a 32 byte seed kept on the phone and is used to generate a garbage key if the ciphertext decryption ever fails. This is done instead of sending an error message to avoid Chosen Cipher-Text Attatcks.

     * **Outputs:** Private seed pair $(d, z)$ (64 bytes, wrapped by platform keystore) and public encapsulation key $\text{pk}_{\text{seal}}$ (800 bytes).

### Step 2: Sign and Append the Enrollment Leaf

* **Plain English:**

  The phone packages both of its new public keys together and signs them with its private Sign Key to prove they belong to the same device. It sends this bundle to your Cloud Function, which writes an immutable **Enrollment Leaf** (`~4.6 KB`) into the user's tamper-proof log in Firestore (`users/{uid}/leaves/{eventId}`). Just putting a public key on a normal Firestore user profile document doesn't count—other phones will only trust keys properly enrolled in the log.

    * [?] ML-DSA-44 (Module-Lattice-based Doigital Signature Algorithm) is used for signing a.k.a. Dilithium. Watch [video 1](#recommended-videos) for a brief introduction. 

* **Technical & Math Details:**

  1. **Construct Signing String (per `plan_2.md`):**

     The signed enrollment payload starts with the version line `localizable-like-v2` and names both public halves (confirm the exact byte/hex delimiter layout against `math.md` before coding):
     
     $$
     M_{\text{enroll}} = \texttt{"localizable-like-v2\textbackslash n"} + \text{encode}(\text{pk}_{\text{sign}},\, \text{pk}_{\text{seal}})
     $$

       * [?] The message text includes a header so that an enrollment signiature is never confused with a signature for a like, withdraw, rotate, etc. When the receiver checks the signiture, the expected header should match the one that was used to create the signiture. If no header was included and the public key and message compination happens to be reused, the receiver would not know if it is a like, a like removal, etc. This is unlikely in my case because different contexts have different messages, but it is good practice. 

  2. **Compute `ML-DSA-44` Signature (`FIPS 204 ML-DSA.Sign`):**

     * Compute public key hash $\text{tr} = \text{SHAKE256}(\text{pk}_{\text{sign}}, 64)$ and message representative (with empty context prefix $\texttt{0x00}\parallel\texttt{0x00}$):
       

       $$
       \mu = \text{SHAKE256}\big(\text{tr} \parallel \texttt{0x00} \parallel \texttt{0x00} \parallel M_{\text{enroll}},\, 64\big)
       $$

       * [?] The public key hash $\text{tr}$ is included in the signiture hash. $\text{tr} = \text{SHAKE256}(\text{pk}_{\text{sign}}, 64)$ bakes it down to 64 bytes. There is an easy way for attackers to find fake public keys that still satisfy later rounding checks. They can use these fake keys to forge signitures and take credit from the key owner, or to impersanate them. Inlcuding the exact public key hash in the signiture check makes this impossible.

       * [?] $\mu$ is the step that combines the message with $\text{tr}$. The two empty bytes $\texttt{0x00}$ are FIPS 204 mandatory header bytes. Typically there is a third item appended called a context string. It is used to specify what type of message this is, but that context is already encoded into the message as "localizable-like-v2\n" in this case. The first means this is standard ML-DSA, and the second is the byte length of the optional context string, which is 0 as already stated.   

     * Draw fresh 32-byte randomness $\text{rnd}$ (note: hedged ML-DSA signatures randomize each stamp, so two signatures over the same message will differ in bytes while both verify) and derive $\rho'' = \text{SHAKE256}(K \parallel \text{rnd} \parallel \mu, 64)$.

       * [?] $\rho''$ is used as a seed to generate the mask y for a signing attempt. y is a 4x1 vector of 256 coefficient polynomials, and is used to mask the secret in $\mathbf{z} = \mathbf{y} + c\mathbf{s}_1$. K is random, was produced earlier from $\xi$, and is used to make $\rho''$ random. rnd is random, produced by the phone, and is also used to make $\rho''$ random. They are both used in case one of them fails. 

     * Run rejection-sampling loop: sample masking vector $\mathbf{y}$ with $\lVert\mathbf{y}\rVert_\infty < \gamma_1$ ($\gamma_1 = 2^{17}$), compute $\mathbf{w} = \mathbf{A}\mathbf{y} \pmod q$, extract $\mathbf{w}_1 = \text{HighBits}_q(\mathbf{w}, 2\gamma_2)$ ($\gamma_2 = (q-1)/88$), derive challenge polynomial $c = \text{SampleInBall}_{39}(\text{SHAKE256}(\mu \parallel \text{w1Encode}(\mathbf{w}_1), 32))$, and compute $\mathbf{z} = \mathbf{y} + c\mathbf{s}_1$.

         * [?] $\lVert\mathbf{y}\rVert_\infty$ means take the absolut value of every coefficient and find the maximum. 

         * [?] The rejection sampling loop runs until y is built correctly. It starts over when any check fails. It uses SHAKE256 to build a 4x1 vector of 256 coefficient polynomials.

         * [?] $\mathbf{w}_1$ is used to create the signature hash. $\mathbf{w}$ can't be used because it would reveal y via $\mathbf{w} = \mathbf{A}\mathbf{y}$  which reveals s via $\mathbf{z} = \mathbf{y} + c\mathbf{s}_1$. 

         * [?] $\mathbf{w}_1$ is created by taking $\mod q = 8{,}380{,}417$ and dividing it into 44 buckets of length $2\gamma_2 = 190{,}464$. This method uses 44 buckets because this creates an acceptable ammount of randomness that effectively hides the value of $\mathbf{w}$. Next, for each coefficient $\mathbf{r}$ in $\mathbf{w}$, the high bit $\mathbf{r}_1$ is found by finding the multiple of $2\gamma_2$ closest to $\mathbf{r}$ and dividing by $2\gamma_2$ to get the bucket index. It helps to draw this part out. Draw a circle with q tickmarks like a clock, where each hour is one of the 44 bucket centers. R falls between the tick marks, and the closest one is the high bit. 
         
         $$
         \mathbf{r}_1 = \frac{\mathbf{r} - (\mathbf{r} \bmod 2\gamma_2)}{2\gamma_2}
         $$
         
         $$
         \mathbf{r}_1 = \frac{(\mathbf{r} + 2\gamma_2) - \big((\mathbf{r} + 2\gamma_2) \bmod 2\gamma_2\big)}{2\gamma_2}
         $$
         
         * [?] If: $\mathbf{r} \bmod 2\gamma_2 > (\mathbf{r} + 2\gamma_2) - \big((\mathbf{r} + 2\gamma_2) \bmod 2\gamma_2\big) - \mathbf{r}$ then: $\mathbf{r}_1$ is the bucket to the right of $\mathbf{r}$  

         * [?] If: $(\mathbf{r} + 2\gamma_2) - \big((\mathbf{r} + 2\gamma_2) \bmod 2\gamma_2\big) - \mathbf{r}$ >= $\mathbf{r} \bmod 2\gamma_2$ then: $\mathbf{r}_1$ is the bcuket to the left of $\mathbf{r}$  

     * Enforce norm bounds $\lVert\mathbf{z}\rVert_\infty < \gamma_1 - \beta$ ($\beta = 78$), $\lVert\text{LowBits}_q(\mathbf{w} - c\mathbf{s}_2, 2\gamma_2)\rVert_\infty < \gamma_2 - \beta$, and hint weight $\lVert\mathbf{h}\rVert_1 \le \omega = 80$, outputting $\text{sig}_{\text{enroll}}$ (2,420 bytes).

  3. **Compute Leaf Hash on Write:**

     The Cloud Function assigns sequence number $\text{seq}$, writes the leaf document, and computes its domain-separated `SHA-512` leaf hash:
     

     $$
     H_{\text{leaf}} = \text{SHA-512}\big(\texttt{0x00} \parallel \text{leaf\_bytes}\big) \in \{0,1\}^{512} \quad (\text{64 bytes})
     $$

### Step 3: Read Back and Verify Enrollment

* **Plain English:**

  The sender's phone does not trust the Cloud Function's "success" response blindly. It immediately reads its own Enrollment Leaf back from Firestore and confirms that the two public keys inside match the exact keys it just generated. If a hacker or buggy server swapped either key in transit, the phone rejects the account setup on the spot. (The leaf remains **Pending** until confirmed in the daily Bitcoin anchor.)

* **Technical & Math Details:**

  1. Check exact byte equality: $\text{pk}_{\text{sign,read}} = \text{pk}_{\text{sign,local}}$ and $\text{pk}_{\text{seal,read}} = \text{pk}_{\text{seal,local}}$.

  2. Recompute $H_{\text{leaf}} = \text{SHA-512}(\texttt{0x00} \parallel \text{leaf\_bytes}_{\text{read}})$.

  3. Run full `ML-DSA.Verify` against $\text{pk}_{\text{sign,local}}$:

     * Check signature byte length ($2,420$ bytes), response norm bound $\lVert\mathbf{z}\rVert_\infty < \gamma_1 - \beta$, and hint count $\lVert\mathbf{h}\rVert_1 \le \omega = 80$.

     * Reconstruct $\mathbf{w}'_1 = \text{UseHint}_q(\mathbf{h}, \mathbf{A}\mathbf{z} - c\mathbf{t}_1 \cdot 2^d \pmod q, 2\gamma_2)$ and verify:
       

       $$
       c_{\text{bytes}} \stackrel{?}{=} \text{SHAKE256}\big(\mu \parallel \text{w1Encode}(\mathbf{w}'_1),\, 32\big)
       $$

## Phase B: Sending a Like ("Wave")

### Step 4: Sign the Like Locally

* **Plain English:**

  When User A likes User B, User A's phone creates a unique `eventId` and stamps a text receipt naming the target user (`peerUid`) and current timestamp using its private Sign Key. Because your server never has User A's private Sign Key, not even you (the app operator) can forge a fake like from User A or redirect their like to someone else.

* **Technical & Math Details:**

  1. Generate a random 16-byte `eventId` and format the exact payload string from `plan_2.md`:
     

     $$
     M_{\text{like}} = \texttt{"localizable-like-v2\textbackslash nlike\textbackslash n"} + \text{hex}(\text{eventId}) + \texttt{"\textbackslash n"} + \text{peerUid} + \texttt{"\textbackslash n"} + \text{str}(\text{clientTime\_ms})
     $$

  2. Sign $M_{\text{like}}$ using `ML-DSA-44` (`FIPS 204 ML-DSA.Sign`) with private seed $\xi$ to produce the 2,420-byte signature $\text{sig}_{\text{like}}$.

### Step 5: Call `giveLike` on the Server

* **Plain English:**

  The phone sends the `eventId`, `peerUid`, timestamp, and signature over HTTPS to the `giveLike` Cloud Function. The server checks that User A is enrolled, that the signature is valid, that the `peerUid` matches what was signed, and that the clock is within a few minutes of server time. If anything fails, the function blocks the call and increments the `refused.likes` counter.

* **Technical & Math Details:**

  The Cloud Function verifies:

  1. $\lvert t_{\text{server}} - t_{\text{client}} \rvert \le \Delta_{\max}$ (a few minutes) and $t_{\text{server}} - t_{\text{client}} < \text{Grace}_{\max}$ (\~5 days).

  2. $\text{ML-DSA.Verify}(\text{pk}_{\text{sign,sender}},\, M_{\text{like}},\, \text{sig}_{\text{like}}) = \text{true}$ where $\text{pk}_{\text{sign,sender}}$ is read from the sender's enrolled/rotated leaf in the log.

  3. On failure, atomically increment `users/{sender}/counters/logTotals.refused.likes.<reason>` by $+1$ and return an error.

### Steps 6–8: Atomic Firestore Transaction (Leaves, Seals, Tags, Cache & Wake-Up)

* **Plain English:**

  Inside a single all-or-nothing database transaction, the server builds the **Like Leaf** (`~7 KB` per copy). To protect privacy, user IDs, names, and photos are **never** stored in plain text inside the leaf. Instead, the server computes anonymous 8-byte **Tags** so each phone can spot its own events, and locks the private details (like `peerUid` and timestamps) inside two separate encrypted envelopes (**Seals**)—one locked with the sender's Seal Key, and one locked with the recipient's Seal Key (which also includes the sender's public Sign Key so the recipient can verify the signature). The server writes one copy to the sender's folder, one copy to the recipient's folder, updates the fast `likeList` cache, and increments `appended.likes` by `+1`.

* **Technical & Math Details:**

  1. **Anonymous Scan Tags (`HMAC-SHA256`):**

     Using each user's 32-byte secret `scanKey` (`users/{uid}/private/log`), compute the 32-byte HMAC and truncate to the first 8 bytes:
     

     $$
     \text{senderTag} = \text{Truncate}_{64}\big(\text{HMAC-SHA256}(\text{scanKey}_{\text{sender}},\, \text{eventId})\big) \quad (\text{8 bytes})
     $$

     $$
     \text{recipientTag} = \text{Truncate}_{64}\big(\text{HMAC-SHA256}(\text{scanKey}_{\text{recipient}},\, \text{eventId})\big) \quad (\text{8 bytes})
     $$

  2. **Encrypt Openings (`ML-KEM-512` + `AES-256-GCM`):**

     * For each party $u \in \{\text{sender}, \text{recipient}\}$, run `ML-KEM.Encaps(pk_seal_u)` (FIPS 203): draw random $m \in \{0,1\}^{256}$, derive $(K_u, r) = \text{SHA3-512}(m \parallel \text{SHA3-256}(\text{pk}_{\text{seal},u}))$, and encrypt $m$ under randomness $r$ to produce the 768-byte ciphertext $c_{\text{KEM},u}$ and 32-byte single-use shared secret $K_u$.

     * Encrypt the plaintext opening $P_u$ (`kind, eventId, ref, seq, at, exp, peer`; 89 bytes for sender, plus 1,312-byte $\text{pk}_{\text{sign,sender}}$ = 1,401 bytes for recipient) using `AES-256-GCM` with key $K_u$, an explicit 12-byte zero nonce $\text{IV} = \texttt{0x00}^{12}$, and empty AAD:
       

       $$
       \text{seal}_u = c_{\text{KEM},u} \parallel \text{AES-256-GCM}_{K_u,\text{IV}=0}(P_u) \parallel \text{tag}_{16}
       $$

       
       yielding **873 bytes** for `sealForSender` and **2,185 bytes** for `sealForRecipient`.

  3. **Atomic Commit:**

     In one Firestore transaction (`create` semantics so duplicate `eventId`s fail):

     * Write identical leaf bytes + per-user `adminOpening` repair fields (\~1,450 bytes) to `users/{sender}/leaves/{eventId}` and `users/{recipient}/leaves/{eventId}` at sequence number $\text{seq}$.

     * Write fast-read row to `likeList` cache and sender's `sent` expiry entry.

     * Increment `users/{sender}/counters/logTotals.appended.likes` by $+1$.

### Steps 9–11: Sender Verifies Read-Back, Inclusion Proof, and Seal

* **Plain English:**

  The server replies with the sequence number and leaf hash, but the sender's phone still refuses to display "Like sent" yet. First, it reads its own leaf back from Firestore and confirms its fingerprint matches. Second, it checks a cryptographic **Inclusion Proof** proving the leaf was also placed inside the *recipient's* tree (so the server didn't silently drop the recipient's copy). Third, it unlocks its own encrypted envelope (`sealForSender`) to confirm the recipient ID inside matches the person it actually liked. Only when all three checks pass does the sender's screen confirm the wave went out.

* **Technical & Math Details:**

  1. **Leaf Hash Check:** Read `users/{sender}/leaves/{eventId}` and confirm $\text{SHA-512}(\texttt{0x00} \parallel \text{leaf\_bytes}) = H_{\text{leaf}}$.

  2. **Recipient Tree Inclusion Proof:**

     Given sibling hash list $\pi = [s_1, s_2, \dots, s_k]$ (each 64 bytes), fold bottom-up using interior-node domain separation:
     

     $$
     h_0 = H_{\text{leaf}}, \qquad h_{i} = \text{SHA-512}\big(\texttt{0x01} \parallel \text{order}(h_{i-1}, s_i)\big)
     $$

     
     Confirm the resulting person root $R_{\text{recipient}} = h_k$ folds via the top-level sibling path into the current signed Head's Merkle root $R_{\text{head}}$.

  3. **Retarget Check (`ML-KEM.Decaps` + `AES-256-GCM`):**

     Run `ML-KEM.Decaps` using private seed pair $(d, z)$ on the 768-byte prefix of `sealForSender` to recover $K_{\text{sender}}$ (implicit rejection substitutes a pseudorandom key derived from $z$ if ciphertext was tampered, causing AES-GCM authentication to fail cleanly), decrypt `AES-256-GCM` with $\text{IV} = \texttt{0x00}^{12}$, and assert $P_{\text{sender}}.\text{peer} = \text{peerUid}_{\text{signed}}$.

## Phase C: Receiving and Verifying a Like

### Steps 12–13: Silent Wake-Up Signal

* **Plain English:**

  When the recipient's leaf document is written, either a live Firestore listener (if the app is open) or a silent background data push (if the app is closed) wakes up the recipient's phone with just the `eventId`. No notification text like "Someone liked you!" is ever sent over the network—the phone will generate its own local banner only after the cryptography checks out.

* **Technical & Math Details:**

  Push payload carries only `eventId` (no untrusted display strings). Any push naming a missing or invalid `eventId` produces zero UI output.

### Steps 14–17: Decapsulate, Verify Sender Key & Signature, and Render

* **Plain English:**

  The recipient's phone downloads its copy of the leaf, verifies its `SHA-512` fingerprint, and unlocks `sealForRecipient` with its private Seal Key. Inside that envelope, it finds the sender's public Sign Key—and then checks the log to verify that this exact key was legitimately enrolled by that sender. Finally, it checks the sender's digital signature over the like. If every check succeeds, the phone displays the like and posts a local notification. If *anything* fails—or if a cache row appears in `likeList` without a matching verified leaf—the phone ignores it completely and shows nothing.

* **Technical & Math Details:**

  1. Compute $H_{\text{leaf}} = \text{SHA-512}(\texttt{0x00} \parallel \text{leaf\_bytes})$.

  2. Decapsulate `sealForRecipient` with recipient's private seed pair $(d, z)$ via `ML-KEM.Decaps`, decrypt via `AES-256-GCM`, and extract $(P_{\text{recipient}},\, \text{pk}_{\text{sign,sender}})$.

  3. Assert $P_{\text{recipient}}.\text{peer} = \text{uid}_{\text{recipient}}$.

  4. Look up the sender's `enroll` (or latest valid `rotate`) leaf in the log and confirm $\text{pk}_{\text{sign,sender}}$ matches the enrolled key in the log (keys found only on a user profile doc or bare seal are rejected).

  5. Reconstruct $M_{\text{like}}$ from the opening fields and assert full `ML-DSA.Verify` (including norm and hint checks) returns `true`.

  6. Compute the **Fold** (live leaves minus any matching `withdraw` or `expire-like` leaves) and render UI strictly from verified fold state, ignoring unbacked rows in `likeList`.

## Phase D: Withdrawing a Like (or Matching / Expiring)

### Steps 18–25: Signed Withdraw & Server-Signed Matches / Expiries

* **Plain English:**

  * **Withdrawing a Like:** If the sender changes their mind, their phone signs a `withdraw` receipt naming the original like's `eventId` and calls `withdrawLike`. The server writes a new **Withdraw Leaf** (`~7 KB`, with its own new document/scan-tag event ID) to both users' folders (keeping the original Like Leaf intact during the 48-hour Grace period), removes the row from the fast `likeList` cache, and wakes the recipient's phone. The recipient verifies the sender's signature on the Withdraw Leaf before removing the like from their screen—so a hacker or rogue server cannot erase a valid like without the sender's signature.

  * **Matching & Expiring:** When two live likes are mutual, or when a 24-hour inbox timer expires, the server signs a **Match Leaf** or **Expiry Leaf** (`~4.5 KB`) using its Cloud KMS **Log Key** (`PQ_SIGN_ML_DSA_44`). Phones verify these server-signed leaves against the Log Key's public key hardcoded ("pinned") inside the app binary.

* **Technical & Math Details:**

  1. **User Withdraw Signature (per `plan_2.md` & `math.md`):**

     The withdraw leaf itself receives a fresh leaf `eventId` (used for Firestore document IDs and `HMAC-SHA256` scan tags), while the signed payload references the **original like `eventId`** and the client clock:
     

     $$
     M_{\text{withdraw}} = \texttt{"localizable-like-v2\textbackslash nwithdraw\textbackslash n"} + \text{hex}(\text{originalLikeEventId}) + \texttt{"\textbackslash n"} + \text{str}(\text{clientTime\_ms})
     $$

     
     *(Note: verify whether `peerUid` is omitted or included against `math.md`—in `plan_2.md`, withdraw signs `withdraw` over the original event ID and client timestamp.)* Signed by sender's `ML-DSA-44` key; verified by Cloud Function and recipient against $\text{pk}_{\text{sign,sender}}$.

  2. **Server-Signed Leaves (`match`, `expire-like`, `expire-match`):**

     Signed via Cloud KMS `PQ_SIGN_ML_DSA_44_EXTERNAL_MU`, where the function computes:
     

     $$
     \mu = \text{SHAKE256}\big(\text{tr}_{\text{log}} \parallel \texttt{0x00} \parallel \texttt{0x00} \parallel \text{leaf\_payload},\, 64\big)
     $$

     
     per FIPS 204 § 6.2 (using empty context prefix $\texttt{0x00}\parallel\texttt{0x00}$). Phones run standard `ML-DSA.Verify` over the leaf payload and empty context against the pinned 1,312-byte `LogKey` public key.

## Phase E: Epochs, Daily Bitcoin Anchoring & Grace Cleanup

### Steps 26–27: Periodic Heads and Daily Bitcoin Anchoring

* **Plain English:**

  Every few minutes (or every 100 leaves), the server bundles all active users' tree fingerprints into a single master **Merkle Root** (`64 bytes`) and signs a summary called a **Head** with its Cloud KMS Log Key. Whenever a user opens the app, their phone checks that its own leaves sit under the latest Head. Once a day, a scheduled function feeds that 64-byte master Merkle Root into **OpenTimestamps**, which hashes it down into a real **Bitcoin transaction**. That Bitcoin block acts as an unchangeable public witness.

* **Technical & Math Details:**

  1. **Per-User Root & Global Epoch Root (with Odd-Node Rules):**

     Each user $u$'s active in-grace leaves (ordered by $\text{seq}$) form a binary Merkle tree over $H_{\text{leaf}}$ using interior node hash $\text{SHA-512}(\texttt{0x01} \parallel L \parallel R)$:

     * **Single-leaf rule:** If a tree has exactly 1 leaf hash $H_0$, its root is $H_0$ itself (do *not* hash $H_0$ with itself).

     * **Odd-level rule ($\ge 3$ nodes):** If a level has an odd number of nodes ($3, 5, \dots$), duplicate the last node at that level and hash $\text{SHA-512}(\texttt{0x01} \parallel H_{\text{last}} \parallel H_{\text{last}})$.

     All user roots $R_u \in \{0,1\}^{512}$ combine using the same tree rules into the global epoch root:
     

     $$
     R_{\text{epoch}} = \text{MerkleRoot}_{\text{SHA-512}}\big([R_{u_1}, R_{u_2}, \dots, R_{u_n}]\big) \in \{0,1\}^{512} \quad (\text{64 bytes})
     $$

  2. **Head Statement:**

     Contains `(epochId, eventCount, R_epoch, prevRoot, removedSeqs)` signed by `LogKey` (`ML-DSA-44`, 2,420-byte signature).

  3. **OpenTimestamps Bridge (`SHA-512` $\to$ `SHA-256` $\to$ Bitcoin):**

     Starting from the 64-byte $R_{\text{epoch}}$, OpenTimestamps applies a deterministic sequence of `SHA-256` append/prepend/hash operations $f_1, \dots, f_m$ to produce the 32-byte Merkle root committed inside a Bitcoin transaction $\text{txid}$, which is mined into a Bitcoin block header $B$.

### Steps 28–31: Phones Confirm Against Bitcoin (Pending $\to$ Settled)

* **Plain English:**

  Both phones download the latest Head and OpenTimestamps proof, compute the Bitcoin transaction ID themselves, and check directly with the **Bitcoin network** (never Firebase) that the transaction sits inside a real Bitcoin block with valid proof-of-work. Until Bitcoin confirms a Head covering a leaf, that leaf stays marked **Pending** and off the settled inbox. Once Bitcoin confirms it, the leaf graduates to **Settled**. Because not even the app operator can rewrite Bitcoin blocks, yesterday's history is now locked in stone.

* **Technical & Math Details:**

  1. Verify `LogKey` signature on the Head against the app's pinned 1,312-byte public key.

  2. Recompute $\text{txid} = f_m(\dots f_1(R_{\text{epoch}})\dots)$ using `SHA-256`.

  3. Query Bitcoin headers from Bitcoin peers/nodes, verify the Merkle path from $\text{txid}$ to block header $B$'s `merkle_root`, and verify proof-of-work difficulty $\text{SHA-256}(\text{SHA-256}(B)) < \text{target}$ along the accepted chain.

  4. Transition all covered leaves from `Pending` to `Settled` and persist $R_{\text{epoch}}$ locally as the latest confirmed anchor root.

### Steps 32–37: Grace Expiration, Deletion & Epoch Rollover

* **Plain English:**

  Leaves are not kept forever—they stay in the database for a **Grace** period of **48 hours** after the last event depending on them leaves the active screen (at most \~5 days total, e.g., when a Match keeps two Likes alive, which in turn keep their Enrollment keys alive). Once Grace ends, a scheduled job permanently deletes those expired leaf documents and adds `+1` to `closed` on the user's counters. The server then starts a new **Epoch** from the remaining active leaves, pointing `prevRoot` back to the last Bitcoin-confirmed root. Phones accept the new Epoch only if `prevRoot` matches what Bitcoin confirmed and none of their still-active (in-Grace) leaves were sneakily deleted early.

* **Technical & Math Details:**

  1. **Deletion & Counter Update:** Delete expired leaf copies and increment `closed.likes` (sender) or `closed.matches` (both users; deleting a withdraw copy does not double-increment `closed.likes`).

  2. **New Epoch Head Validation:** When the next anchored Head arrives with `(R_new, prevRoot, removedSeqs)`:

     * Assert $\text{prevRoot} = R_{\text{confirmed}}$ (the last Bitcoin-anchored root stored on the phone).

     * Assert every locally stored $H_{\text{leaf}}$ whose grace window is still open remains present in the phone's rebuilt tree under $R_{\text{new}}$.

     * Assert every $\text{seq} \in \text{removedSeqs}$ corresponds to a leaf whose grace period has genuinely elapsed.

## Phase F: Key Rotation & The Second Check (Audit Totals)

### Key Rotation (Up to 3 Times per UTC Day)

* **Plain English:**

  If a user wants to replace their device keys, their phone generates a fresh Sign Keypair and Seal Keypair and uses their **previous** private Sign Key to sign a `rotate` leaf introducing the new public keys (capped at 3 rotations per UTC day). The phone keeps all old private Seal Keys around so it can still unlock older messages sealed before the rotation, while old leaves remain valid until their Grace windows finish.

* **Technical & Math Details:**

  $$
  M_{\text{rotate}} = \texttt{"localizable-like-v2\textbackslash nrotate\textbackslash n"} + \text{hex}(\text{eventId}) + \texttt{"\textbackslash n"} + \text{hex}(\text{pk}_{\text{sign,new}}) + \texttt{"\textbackslash n"} + \text{hex}(\text{pk}_{\text{seal,new}}) + \texttt{"\textbackslash n"} + \text{str}(\text{clientTime\_ms})
  $$

  
  Signed under $\text{sk}_{\text{sign,prev}}$ via `ML-DSA-44` (max 3 `rotate` leaves per account per UTC day; initial enrollment does not count toward the 3-per-day limit). Prior `ML-KEM-512` seed pairs $(d_i, z_i)$ are retained in wrapped local storage until all leaves encrypted to $\text{pk}_{\text{seal},i}$ exit grace.

### The Second Check (`users/{uid}/counters/logTotals`)

* **Plain English:**

  Because the app silently hides invalid leaves instead of showing scary error popups, a silent bug could make likes disappear without anyone noticing. To catch that, the server maintains a counter document (`logTotals`) tracking `appended`, `refused`, and `closed` events. Every time the app opens, the phone compares the server's `appended` count against its own local accounting—and raises a diagnostic alarm if the numbers don't add up or if the daily Bitcoin anchor falls behind by more than a day.

* **Technical & Math Details:**

  On every app open, for both `likes` and `matches`, the phone verifies the invariant:
  

  $$
  \text{Server } \texttt{appended} = \text{Settled} + \text{Pending} + \text{Rejected} + \text{Unread}
  $$

  
  Additionally, while leaves remain in grace, the grace recount filters specifically to **sent like copies** on that account whose `adminOpening.senderPub` equals the sign public key in that account's enrollment leaf (excluding received likes sitting on the same account):
  

  $$
  \text{Active sent in-grace like copies} + \texttt{closed.likes} = \texttt{appended.likes}
  $$

  $$
  \text{Active in-grace match copies} + \texttt{closed.matches} = \texttt{appended.matches}
  $$

  
  If either equation fails—or if $t_{\text{now}} - t_{\text{last\_confirmed\_anchor}} > 24\text{h} + \Delta_{\text{block}}$—the client triggers an integrity alarm.

## Phase G: Implementation Notes & Recommended Stack

* **Client (Flutter — Android, iOS & Web):**

  * `pqcrypto` (`0.4.x`, pure Dart so Android, iOS, and Web share one implementation) using `DilithiumParams.mlDsa44` (`1,312` / `2,420` bytes) and `PqcKem.kyber512` (`800` / `768` / `32` bytes). Validate against a NIST Known Answer Test vector first to confirm FIPS domain-separation bytes are active.

  * `package:cryptography` for `AES-256-GCM` (explicitly passing a 12-byte zero nonce `Uint8List(12)`—never reuse a KEM shared secret).

  * `package:crypto` for `HMAC-SHA256` (truncated to 8 bytes), `SHA-512`, and `SHA-256`.

  * Custom Merkle tree builder implementing the exact `0x00` / `0x01` domain prefixes, single-leaf identity root rule, and odd-level last-node duplication rule (do *not* use a generic Merkle library that sorts children or uses `SHA-256`).

* **Server (Node 22 Cloud Functions + Cloud KMS):**

  * Google Cloud KMS key configured with `PQ_SIGN_ML_DSA_44` (and `PQ_SIGN_ML_DSA_44_EXTERNAL_MU` when passing precomputed 64-byte $\mu$).

  * `@noble/post-quantum` (`ml_dsa44`, `ml_kem512`) for verifying user signatures and encapsulating seals.

  * Built-in `node:crypto` for `AES-256-GCM` (with `Buffer.alloc(12)` zero nonce), `HMAC-SHA256`, `SHA-512`, and `SHA-256`.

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