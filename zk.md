# Zero-Knowledge Proofs

## Definition

A cryptographic method that allows one party (the **prover**) to convince another party (the **verifier**) that they know something without revealing that information itself.

### Example
You are over 18 or over 21 and want to enter a club. Instead of showing your personal ID, you can prove your age at the entrance using zero-knowledge proofs, without revealing your exact age or other personal information.

---

## ZK Terminology

### 1. Claim/Statement
A **claim** or **statement** is an assertion that something is true. In the context of zero-knowledge proofs (ZKPs), it refers to the property being proven without revealing additional information.

- It is the claim the prover is making about the witness

**Example:** "I am over the minimum age, so I can enter the adults-only club."

---

### 2. Private and Public Inputs

#### Private Inputs
Inputs that are only known to the prover and not to the verifier.

**Example:**
```
{my_age} is over the minimum age, so can I enter the club?
```
Here, `my_age` is the private input.

#### Public Inputs
Inputs that are known by both the prover and the verifier.

**Example:**
```
my_age is over the {minimum_age}, so can I enter the club?
```
Here, `minimum_age` is the public input.

---

### 3. Constraint
A mathematical condition which must be satisfied in order for the claim to be valid. Constraints define the rules the input must follow.

**Example:**
```
my_age is over the minimum age, so can I enter the club?
```
The constraint is: `my_age >= min_age`

---

### 4. Circuit
A system of constraints that makes up the circuit—a series of mathematical relations and operations. A circuit defines how the constraints work together.

**Example:**
```
my_age is over the minimum age, so can I enter the club

Circuit: my_age >= minimum_age && my_age <= maximum_age
```

---

### 5. Witness
The set of private values that allow a prover to demonstrate that their claim or statement is valid/true. The witness includes the private inputs but can also include intermediate calculations. The witness must satisfy the constraints of the circuit.

---

### Prover and Verifier

**Prover:** The entity that generates the proof of computation to demonstrate knowledge of the witness while satisfying the circuit constraints.

**Verifier:** The entity that checks whether the proof is valid.

---

## Trusted Setup

A **trusted setup ceremony** is a procedure that is done once to generate some data that must be used every time the cryptographic (ZK in this instance) protocol is run.

### Key Concepts

#### 1. Toxic Waste
When a trusted setup is created, random values are generated. If these values are leaked or compromised, an attacker can forge invalid proofs that will pass verification. These values should be securely destroyed after the setup.

#### 2. Common Reference String (CRS)
A set of public parameters that both the prover and verifier use in the proof generation and verification process.

#### 3. Structured Reference String (SRS)
A specific type of CRS that stores structured data, such as elliptic curve points, where these points are derived from the secret data.

#### 4. Multi-Party Computation (MPC)
Multiple parties contribute to create the secret data. After creating the secret data, each party's contribution ensures that as long as one participant is honest, the toxic waste cannot be reconstructed.

#### 5. Powers of Tau
Elliptic curve points generated using MPC. Each power of tau is created using secret generated points.

#### 6. Polynomial Commitment
A cryptographic method that allows you to commit to a specific polynomial while keeping the coefficients of the polynomial secret. One type of commitment scheme is **KZG commitment**.

---

### Trusted Setup Examples

#### 1. Circuit-Specific Setup
The cryptographic parameters need to be regenerated for every circuit.

**Example: Groth16**
- **Two-step setup:**
  - **Phase 1 (Powers of Tau):**
    - Generates a general-purpose SRS for circuits of a certain size
    - This setup is not circuit-specific and can be reused
    - Generates the Structured Reference String (SRS) containing the encoded powers of tau as elliptic curve points
    - These are the g^τ, g^τ², etc. elements
  
  - **Phase 2:**
    - The powers of tau are combined with circuit constraints to produce an extended SRS (with its own toxic waste)
    - This generates:
      1. A proving key
      2. A verification key

#### 2. Universal Setup
The cryptographic parameters can be reused for circuits up to a certain size.

**Example: PLONK**
- Universal and updatable SRS
- Multiple circuits can share the same setup as long as they fit within a size constraint
- The powers of tau process generates the SRS, which is then used for polynomial commitments
- PLONK commonly uses the **KZG commitment** scheme, where polynomials are committed using the powers of tau and evaluated at a specific challenge point

---

## Zero-Knowledge Proof of Computation

Most ZK proofs are not just about proving knowledge of a secret; more often they are used to prove correct computation. By creating a proof of computation, we indirectly create a proof of knowledge of the private inputs. We're essentially wrapping up this proof of knowledge into a proof of computation.

### Example
```
I am over 18, therefore I can enter the club.

Instead of proving the actual age, we are proving that our age is more than the minimum age of 18.
```

Here we are proving that we performed this computation correctly; therefore, we must have inputs which satisfied the constraints. That's why we use terms like "circuits."

These **circuits** represent the computational steps being verified. A circuit is essentially a mathematical representation of the computation with inputs, operations, outputs, etc.

> **Note:** ZK in the above example appears to be proving knowledge, but actually under the hood you're proving valid computation.

---

## ZKP Requirements

### 1. Completeness
If the statement is valid, a prover must always be able to convince a verifier if they have knowledge of the witness.

### 2. Soundness
It must be practically impossible for a dishonest prover to convince an honest verifier with an invalid witness.

---

## ZK in Practice

ZK systems consist of two components:

### 1. Frontend
The frontend is the constraint system. It is where the problem is defined mathematically—basically the circuits that use languages like **Circom** or **Noir**.

### 2. Backend
Takes the compiled circuits and creates the proof, verifies the proof (or can create a verifier contract for on-chain verification).

---

## Example ZK Projects

In blockchain, ZK proofs address two major issues:

### 1. Privacy
- Crypto mixers (e.g., Tornado Cash)
- Private airdrops
- Private voting
- ID management (e.g., Polygon ID)
- On-chain KYC

### 2. Scalability
- Layer 2 (L2) rollup solutions
- Improves the scalability of blockchains like Ethereum

---

## Resources

For developers interested in building with zero-knowledge proofs:
- Learn circuit development with Circom or Noir
- Explore ZK frameworks like snarkjs, PLONK implementations
- Understand commitment schemes (KZG, IPA, FRI)
- Study existing ZK applications on Ethereum and other blockchains


some refs