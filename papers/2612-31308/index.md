# IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication

- Paper: [2612.31308](https://arxiv.org/abs/2612.31308v1)
- Authors: Swagatika Sahoo, Hamidreza Fereidouni, Abdelhakim Senhaji Hafid
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time. Current frameworks often rely on centralized trust, disclose user data, or incur high computation and communication overhead. This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems. IoTAuth integrates four mechanisms. (1) Cheon-Kim-Kim-Song (CKKS) homomorphic encryption evaluates behavioral features on ciphertexts only. The access decision is derived through masked threshold decryption, so no single party holds the decryption key. (2) A two-phase validator election based on a Verifiable Random Function and on merit makes committee selection unpredictable and rotates membership. (3) The committee re-executes batched encrypted evaluation and federated training and certifies each batch with one aggregate Boneh-Lynn-Shacham (BLS) signature. On-chain slashing penalizes provable faults. (4) World Wide Web Consortium (W3C) Decentralized Identifiers and Verifiable Credentials remove the certificate authority (CA) from the runtime authentication path, while enrollment stays anchored in the CA. We analyze security under the Dolev-Yao adversary model, covering Sybil attacks, replay attacks and model poisoning within the stated scope of each defense. On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. Hyperledger Caliper measures 36.2 to 42.5 transactions per second per sidechain for request submission. Encrypted evaluation takes 1.97 s per request on two virtual CPUs and is the main throughput limit, while BLS signing, verification and threshold decryption add only milliseconds.

## Summary (pipeline, original wording)

_No summary generated._
