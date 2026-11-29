# Cryptography (pp. 4–32)

plaintext → readable input  
ciphertext → encrypted output  
key → value controlling a cryptographic operation  
nonce → value intended for one use in a given context  
IV → initialization value, with requirements determined by the algorithm  
digest → fixed-length output of a hash

| Primitive | Key model | Main uses |
|---|---|---|
| Symmetric encryption | Shared secret | Efficient bulk encryption, e.g. AES. RC4 is a historical stream cipher. |
| Asymmetric cryptography | Public/private pair | Public-key encryption, key establishment and signatures, depending on the algorithm. |
| Cryptographic hash | Unkeyed | Digests for integrity workflows. Authenticity needs a trusted digest, keyed MAC or signature. |

hash properties - deterministic, fixed-length output, efficient computation, avalanche effect and resistance to preimages, second preimages and collisions.

- Preimage resistance → given a digest, finding a matching input should be hard.
- Second-preimage resistance → given a specific input, finding a different input with the same digest should be hard.
- Collision resistance → finding any two distinct inputs with the same digest should be hard.
- Ideal n-bit hash → roughly 2^n work for preimage search, 2^(n/2) for a collision. A 32-bit digest has collision scale around 65,536 samples. The 50% threshold is about 77,163 samples. Approximation for k samples → probability ≈ 1 − exp(−k(k−1)/2^(n+1)).

## MD5

Message Digest Algorithm 5 - 128-bit digest. Processes 512-bit blocks as 16 little-endian 32-bit words. Four 32-bit registers begin at A = `67452301`, B = `EFCDAB89`, C = `98BADCFE`, D = `10325476` (hex).

processing stages (5) - append a 1 bit and enough zeroes to reach 448 modulo 512, append original length as 64-bit little-endian, initialize registers, compress each block, serialize final state as a digest.

- Compression has four rounds of 16 operations. For working words b, c, d the Boolean functions are F = (b AND c) OR ((NOT b) AND d), G = (b AND d) OR (c AND (NOT d)), H = b XOR c XOR d, I = c XOR (b OR (NOT d)).
- Each operation combines a register, round function, selected block word and sine-derived constant, rotates that sum and adds it to another register. Arithmetic is modulo 2^32. Add the final working words back to the input chaining state after each block.
- Padding rule → for bit length L, zeroes = (448 − (L + 1)) mod 512. Total length = L + 1 + zeroes + 64.

| Input length | Zeroes | Padded length | Blocks |
|---|---:|---:|---:|
| 11 bytes | 359 | 512 bits | 1 |
| 56 bytes | 511 | 1,024 bits | 2 |
| 1,000 bytes | 127 | 8,192 bits | 16 |

Worked first operation for `abc` → M[0] = `80636261`, M[14] = `00000018`, T[1] = `D76AA478`. F = `98BADCFE`. Sum = `57CE06D8`. Rotate left by 7 → `E7036C2B`. Add B → `D6D117B4`. Published digest → `900150983cd24fb0d6963f7d28e17f72`.

Avalanche measure → XOR the two digests, count set bits, divide by digest length. The deck's MD5 `cat` / `cot` pair differs in 81 of 128 digest bits (63.3%). Those input strings differ by three bits in their ASCII encodings. Good diffusion and collision resistance are separate properties.

Legacy use includes checksum comparison for files. MD5 has practical collisions and is unsuitable for signatures, certificates and adversarial integrity checks. Fast general-purpose hashes are also unsuitable for password storage. Use a dedicated salted password-hashing scheme.

## SHA Family

| Algorithm | Digest | Block | Word | Rounds |
|---|---:|---:|---:|---:|
| SHA-1 | 160 bits | 512 bits | 32 bits | 80 |
| SHA-224 / SHA-256 | 224 / 256 bits | 512 bits | 32 bits | 64 |
| SHA-384 / SHA-512 | 384 / 512 bits | 1,024 bits | 64 bits | 80 |
| SHA-3 | Variant-dependent | Sponge rate depends on variant | Keccak lanes | Keccak permutation |

SHA-0, SHA-1 and SHA-2 use iterative Merkle–Damgård-style processing. SHA-3 uses a sponge construction. SHA-1 collisions have been demonstrated. SHA-256 is a SHA-2 option for general digests, with 128-bit ideal collision strength.

### SHA-1

Append a 1, pad to 448 modulo 512 and append a 64-bit big-endian length. Parse 16 big-endian words and expand to 80 using `W[t] = ROTL1(W[t−3] XOR W[t−8] XOR W[t−14] XOR W[t−16])`. Five working registers are updated each round. Calculate `temp = ROTL5(a) + f(b,c,d) + e + W[t] + K` modulo 2^32, then shift the registers with a 30-bit left rotation of b into c. Add the result back to the chaining state.

Stages of 20 rounds → choose (`5A827999`), parity (`6ED9EBA1`), majority (`8F1BBCDC`), parity (`CA62C1D6`). For `abc`, W[0] = `61626380`, W[15] = `00000018` and W[16] = `C2C4C700`. Round zero gives temp = `0116FC33`.

### SHA-256 and SHA-512

- SHA-256 pads to 448 modulo 512 then appends a 64-bit length. Expand 16 words to 64. For t ≥ 16, W[t] = σ1(W[t−2]) + W[t−7] + σ0(W[t−15]) + W[t−16], modulo 2^32. Small σ0 uses right rotations 7 and 18 and shift 3. Small σ1 uses rotations 17 and 19 and shift 10.
- SHA-512 pads to 896 modulo 1,024 and appends a 128-bit length. Expand 16 words to 80 using the same recurrence modulo 2^64 with SHA-512 functions. Small σ0 uses rotations 1 and 8 and shift 7. Small σ1 uses rotations 19 and 61 and shift 6.
- Both use eight working registers. Each round computes T1 from h, the large Σ1 of e, Choose(e,f,g), a round constant and the schedule word. T2 combines the large Σ0 of a with Majority(a,b,c). Shift the registers while setting a to T1 + T2 and e to d + T1. Then feed forward by adding working registers to the chaining state.

## RC4

Rivest Cipher 4 - byte-oriented symmetric stream cipher. A key initializes a permutation S of 0–255. The cipher emits a keystream the same length as the input. Encryption and decryption both XOR the data with that stream. Stream ciphers do not need block padding.

1. Key-Scheduling Algorithm (KSA) → start with S[i] = i and j = 0. For each position i, set j = (j + S[i] + K[i mod key length]) mod N, then swap S[i] and S[j].
2. Pseudo-Random Generation Algorithm (PRGA) → reset i and j to zero. For each output, increment i modulo N, add S[i] to j modulo N, swap S[i] and S[j], then emit S[(S[i] + S[j]) mod N].

Worked reduced example → N = 8, key [1, 2, 3, 6]. First KSA swap uses j = 1. Final permutation is [2, 3, 7, 4, 6, 0, 1, 5]. First four stream values [5, 1, 0, 1] XOR plaintext [5, 2, 7, 1] to give [0, 3, 7, 0]. The same stream restores the plaintext by XOR.

Full-width test vector → key `Key`, text `Plaintext`, stream `EB 9F 77 81 B7 34 CA 72 A7`, ciphertext `BB F3 16 E8 D9 40 AF 0A D3`. First byte → `50 XOR EB = BB`.

RC4 has measurable output biases. WEP's small IV space and use of related RC4 inputs compound these weaknesses. Reused keystream loses confidentiality because XORing two ciphertexts cancels the common stream. RC4 is legacy technology and was prohibited in TLS.

# Penetration Testing Methodology (pp. 33–65)

penetration test - authorized, goal-directed assessment of defined systems to validate the impact of weaknesses and support remediation.

- Vulnerability assessment identifies and prioritizes weaknesses, often across a broad inventory. A penetration test establishes whether approved evidence demonstrates a realistic impact. An audit checks against policies, controls or compliance criteria.
- White-box → full disclosure such as source, architecture and accounts. Black-box → little or no internal knowledge. Grey-box → partial access or knowledge, such as a normal user account.
- Example → in an authorized test of a banking app, validate that each customer can only access their own records. Compare evidence with the expected object-level authorization policy and recommend server-side checks.

## Six Phases

1. **Reconnaissance** maps assets, domains, public exposure and relevant technologies. Passive research uses existing records. Active interaction with systems requires scope and timing controls. Output → scoped inventory and assumptions.
2. **Scanning** confirms reachable hosts, services and potential weaknesses. Discovery, service identification and vulnerability assessment answer different questions. Review unexpected exposure, such as a database reachable from an untrusted zone. Output → evidence for prioritized findings.
3. **Gaining access / validation** determines whether a suspected issue has a demonstrable security impact. Categories in the slides include credential weaknesses, vulnerable services and missing authorization. Use approved accounts, minimum evidence and agreed stop conditions. Output → verified impact or documented uncertainty.
4. **Creating access** evaluates what kind of access a validated issue could grant (application, network, system or cloud identity). The EC2 example illustrates several access-control layers. Review security groups, identity permissions, patching and logging to understand the possible blast radius.
5. **Maintaining access** evaluates the persistence risk of an established foothold. Defenders should review persistent accounts, services, configuration changes and unusual network activity. SolarWinds illustrates long dwell time in a supply-chain compromise. Record and remove temporary test artifacts and verify cleanup.
6. **Reporting** records scope, methodology, evidence, risk and corrective actions. Explain which confidentiality, integrity and availability properties were affected, then retest fixes and document remaining risk.

Engebretson's four-step teaching cycle → reconnaissance → scanning → gaining access → maintaining access. The six-phase slide model separately calls out creating access and reporting.

### Quantitative Concepts

- Workload grows as hosts × ports. A /24 has 254 conventional usable addresses. Multiplying by 65,535 gives 16,645,890 host-port pairs. Actual run time also depends on concurrency, filtering, latency and retransmissions. Use sizing to estimate assessment load and agree rate and availability limits.
- For L independent positions with C choices each, ideal keyspace = C^L. At a constant R candidates/sec, exhaustive search takes C^L/R seconds and uniform average search takes half that. Human choices are rarely uniform. Salts prevent reuse of precomputed results across accounts and slow password-hashing functions raise the cost of guesses.

### Reporting

process (8) - collect evidence → validate → assess risk → write → review → remediate → retest → close

- Executive summary for managers → objective, scope, overall assessment, key risks and priority actions.
- Assessment details for project and security leads → dates, systems, assumptions, methods and constraints.
- Technical findings for implementers → affected assets, evidence, severity rationale, impact, remediation, owner and retest result. Protect secrets and sensitive data in evidence.

| Methodology | Main course distinction |
|---|---|
| OSSTMM (ISECOM) | Repeatable, measurable testing across human, physical, wireless, telecommunications and data networks. |
| PTES | Pre-engagement, intelligence gathering, threat modeling, vulnerability analysis, exploitation, post-exploitation, reporting. |
| NIST SP 800-115 | Planning, discovery, attack and reporting. |
| OWASP Web Security Testing Guide | Web application test categories and assessment guidance. |

# Legal Framework & Professional Conduct (pp. 66–73)

Course focus → documented permission from an authorized owner, precise scope and rules of engagement. Reachability gives no permission. Third-party or hosted assets may require separate authorization.

rules of engagement - named systems/sites and exclusions, test window, permitted techniques, emergency contacts and stop conditions, evidence handling and retention, liability, written authorization signed by an authorized person

- During the engagement → stay within scope, log work, minimize access to confidential data, escalate critical findings and stop on unexpected disruption or withdrawal of permission.
- Afterward → remove test artifacts, deliver encrypted reports to authorized recipients, dispose of retained data on schedule, preserve confidentiality and retest fixes.
- Consequences discussed in class include civil claims, criminal exposure, contractual penalties and professional discipline. CEH, OSSTMM Professional Security Tester and CISSP are examples used in the slide discussion of professional ethics.

Statutes discussed in the slides (course reference):

- US → Computer Fraud and Abuse Act (18 USC §1030), access-device fraud (§1029), USA PATRIOT Act amendments and state computer crime statutes. The course emphasizes scope boundaries and cross-border questions.
- India → Information Technology Act, 2000 and the 2008 amendment. §43 covers specified acts without permission and civil compensation. §66 addresses §43 conduct committed dishonestly or fraudulently. The deck also discusses §43A (security practices and sensitive data), §65 (tampering with required computer source documents), and §72 (breach of confidentiality/privacy in the circumstances described by that section).

# Penetration Testing Tool Taxonomy (pp. 74–78)

| Category | Examples and what they produce |
|---|---|
| Reconnaissance | WHOIS and DNS utilities provide registration or naming data. HTTrack makes offline copies for content review. |
| Discovery and assessment | Nmap describes reachable systems and services. Vulnerability scanners flag potential weaknesses that need validation. |
| Web inspection | An intercepting proxy can show HTTP request/response behavior and help review controls. |
| Validation | Frameworks such as Metasploit support authorized validation. Credential-audit utilities evaluate password policy and hash exposure. |
| Post-assessment | Session and evidence tooling helps document impact, support detection review and verify cleanup. |

References used in slides → Engebretson, *The Basics of Hacking and Penetration Testing* (2013), Simpson, *Hands-On Ethical Hacking and Network Defense* (2010), and the cryptographic specifications and standards named in the deck.
