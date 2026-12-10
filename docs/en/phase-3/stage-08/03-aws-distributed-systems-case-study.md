# 03 — Industrial Case Study: Distributed Systems at AWS

[Stage 08 Index](./README.md) | [Previous: 02 — Temporal Logic of Actions in TLA+ & TLC Model Checker](./02-tla-plus-and-tlc.md) | [Next: 04 — SPIN, Promela & Counterexample Debugging](./04-spin-promela-and-debugging.md)

---

For decades, a myth held back formal methods adoption outside aerospace and microprocessors: *"Formal verification requires a team of PhDs, takes years to prove a single program, and cannot keep up with agile software engineering."* In 2015, **Amazon Web Services (AWS)** engineers—Chris Newcombe, Tim Rath, Fan Zhang, Bogdan Munteanu, Marc Brooker, and Michael Deardeuff—shattered that myth by publishing *"How Amazon Web Services Uses Formal Methods"* in *Communications of the ACM* [5].

The paper showed how ordinary distributed-systems engineers learned **TLA+ and TLC** and uncovered severe, subtle flaws in foundational cloud services—**S3**, **DynamoDB**, **EBS (*Elastic Block Store*)**, and **internal distributed lock managers**—bugs that had survived rigorous expert design reviews and extensive automated test suites [5].

---

## Concepts and Terminology

### 1. Distributed-Systems Failure Vocabulary
* ***Crash-Stop* vs. *Crash-Recovery* Failures:** Under *crash-stop*, a crashed server never returns; under *crash-recovery* (cloud reality), the server reboots losing all volatile RAM while keeping only what it had previously flushed to disk before the crash.
* **Network Partition:** When cables, switches, or congestion isolate two server groups: Group A thinks Group B is dead, and Group B thinks Group A is dead, even though both remain alive and serving clients.
* ***Split-Brain*:** The worst nightmare of replicated storage: during a partition or extreme message delay, two distinct servers simultaneously believe they are the **exclusive leader** (or lease holder) and accept conflicting writes, corrupting customer data.
* ***Lease* and *Epoch* / *Term*:** A *lease* is a lock with an expiration deadline; an *epoch* is a monotonically increasing counter identifying leadership generations, preventing a delayed old leader from overwriting decisions of a newer leader.
* **Small Scope Hypothesis:** A crucial empirical observation behind TLC usage: nearly all logical bugs in distributed protocols already manifest in tiny instances—e.g., 2 to 3 nodes, a handful of messages, and 1 or 2 faults [5].

---

## 1. Why Tests and Reviews Fail on Distributed Systems

At AWS, services like S3, DynamoDB, and EBS run continuously across tens of thousands of machines. Events deemed "rare" in a lab (packet drops, long GC pauses, reboots mid-reconfiguration) happen **every day** at global scale [5]. In that environment, traditional methods fail for three structural reasons [5]:

1. **Unit, Integration, and *Fuzz* Testing:** Even injecting random faults millions of times, a randomized test picks **one** trace out of trillions of combinations. If a bug requires a specific sequence of **dozens of concurrent steps** in a rare order, the odds of random testing hitting that sequence are practically zero.
2. **Human Code and Design Reviews:** Engineers reason very well about the "happy path" and about a single isolated failure ("what if the leader crashes right now?"). Yet when three asynchronous events intersect—*Node A hits a network delay + Node B starts a configuration change + Node C reboots from disk and reads a stale message*—human intuition loses track of state combinations.
3. **Asymmetric Cost of Failure:** In cloud infrastructure, a protocol bug rarely shows up as a clean `HTTP 500`; it can cause **silent data loss** or **permanent replica divergence**, both catastrophic for the business [5].

### 1.1 Concrete Example of How a Protocol Bug Escapes Review

Consider a simplified distributed lock protocol using *leases*, where only the current holder may write to a storage volume:
1. Server **A** acquires the *lease* at epoch `e = 1`.
2. **A** hits a long pause (or network delay) and still believes its *lease* is valid.
3. The coordinator detects that **A**'s *lease* expired and grants a new *lease* at epoch `e = 2` to server **B**.
4. **B** starts writing data to the volume.
5. **At that exact instant**, the delayed write message that **A** sent in epoch `1` arrives at the storage volume—and if the volume does not validate epoch `e` inside each atomic write operation (or if **A** fails to reload the epoch after a partial reboot), **A**'s stale write overwrites **B**'s fresh write!

A human reviewer inspects **A**'s code, sees `if (has_lease) write();`, and approves! A quick unit test where the lease never expires mid-write also passes! **TLC**, by explicitly modeling arbitrary message delays (`msgs' = msgs \cup {m}`) and lease expiration, discovers this interleaving in seconds:

```mermaid
sequenceDiagram
    participant A as "Server A (Epoch 1)"
    participant Coord as "Lease Coordinator"
    participant B as "Server B (Epoch 2)"
    participant Disk as "Storage Volume"

    A->>Coord: Acquires lease (epoch = 1)
    A->>A: Long pause / network delay after checking "has_lease"
    Note over Coord: Timeout! Coordinator expires A's lease
    Coord->>B: Grants new lease (epoch = 2)
    B->>Disk: Writes block X (new value, epoch = 2)
    A->>Disk: Delayed write from A arrives (epoch = 1)!
    Note over Disk: If disk fails to check epoch = 2, A corrupts block X!
```

If **B** additionally reboots (*crash-recovery*) and loses a volatile variable holding the last known epoch, we get the exact class of multi-step asynchronous failure sequences that traditional testing misses [5].

---

## 2. What AWS Discovered with TLA+ (Newcombe et al., 2015)

Newcombe et al. (2015) [5] documented the practical adoption of TLA+ (and PlusCal) + TLC by AWS engineers across multiple core systems:

| AWS Service / Component | What Was Modeled in TLA+ | Documented Discovery and Impact |
| :--- | :--- | :--- |
| **S3** | Internal state-management, replication, and fault-tolerance protocols | Uncovered subtle *bugs* in new algorithms still at the design stage; gave teams confidence to apply aggressive optimizations without breaking invariants [5] |
| **DynamoDB** | Replication and group membership / multi-replica consensus protocol | Found a **real bug with a 35-step counterexample** involving simultaneous failures and reconfigurations that had already passed all design reviews [5]! |
| **EBS (*Elastic Block Store*)** | Replicated volume management and crash recovery | Identified corner-case recovery bugs that would have taken months to surface in testing or appeared only under extreme production load [5] |
| **Internal Distributed Lock Manager** | *Lease* and failure-detection protocol | Exposed mutual-exclusion violations under message and clock delays, guiding fixes prior to deployment [5] |

```mermaid
flowchart TD
    DESIGN["Design Doc & Human Review"] -->|"Formalization in TLA+ (100 to 1000 lines)"| SPEC["Mathematical Spec + Invariants"]
    SPEC -->|"Exhaustive Search by TLC (Small Scope)"| TLC["TLC Checker (BFS / DFS)"]
    TLC -->|"Counterexample Found (e.g. 35 steps in DynamoDB)"| FIX["Fix Algorithm Before Coding"]
    FIX --> SPEC
    TLC -->|"0 Errors + Validated Optimizations"| PROD["Confident Production Implementation"]
```

### 2.1 Why Did They Choose TLA+ Over Other Approaches?

In the paper, the authors explain that they evaluated interactive theorem provers (such as Rocq/Isabelle, covered in Stage 06), yet chose **TLA+ / TLC** for distributed-protocol design because [5]:
* Systems engineers learn TLA+ and write useful specifications within **roughly 2 to 3 weeks** of study/practice, without needing a PhD in logic [5].
* Typical AWS specifications run **100 to 1,000 lines**, concise enough to evolve alongside the design [5].
* TLC's error feedback is **immediate and concrete** (a numbered sequence of states leading to the bug), whereas manual proofs take far longer whenever the algorithm changes.

---

## 3. Four Engineering Lessons from the AWS Case Study

The methodological conclusions of Newcombe et al. (2015) form the gold standard for industrial model checking [5]:

1. **Verify the *Design*, Not Just the Code:** Catching a 35-step protocol flaw *before* writing thousands of lines of production code saves months of rewrites and prevents severe production outages [5].
2. **Rely on the *Small Scope Hypothesis* to Hunt Logical Bugs:** TLC does not mathematically prove the $N = 10{,}000$ server case, yet DynamoDB's famous 35-step bug and the S3/EBS flaws all manifested in tiny models (few nodes and few simultaneous faults) where TLC can be exhaustive [5].
3. **Formal Verification Unlocks Aggressive Optimizations:** This benefit often surprises beginners. Without formal verification, conservative teams keep slow locks and redundant synchronizations out of fear of breaking something when optimizing. With a TLC-validated specification, AWS engineers could **strip out unnecessary steps and locks** with mathematical confidence that invariants still held [5].
4. **Mind the *Code-to-Model Gap*:** TLA+ verifies the **abstract algorithm**, not C++/Java/Rust code, compiler behavior, or memory bugs! Faithful implementation requires engineering discipline to close that gap: tying specs to trace validation tests and applying code verifiers such as **CBMC / Kani** (Stage 09) and **Frama-C** (Stage 12) to the real code.

---

## 4. Critical Pitfalls

1. **Trying to Model Implementation Details in TLA+:** Putting JSON parsers, TCP sockets, and thread pools inside a TLA+ model blows up TLC's state space in seconds. Model exclusively the **essential logical state** (epochs, quorums, disk vs. volatile memory, in-flight messages).
2. **Forgetting Adversarial Environment Actions:** If your TLA+ model only allows flawless send and receive with no `Crash`, message loss, duplication, or reordering, TLC will approve a brittle protocol that breaks on the first unplugged cable in production.
3. **Thinking TLA+ Replaces Code Verification:** Even with a spotless TLA+ model (`0 errors`), C/Rust code can still suffer *buffer overflow*, *integer overflow*, or coding mistakes—which is exactly why we study CBMC, Kani, and CPAchecker in Stages 09 and 10!

---

## 5. Lab Guide (Week 15 — Part 3)

Connect Newcombe et al. (2015) [5] directly to your TLC practice:

1. **Guided Reading:**
   * Read *"How Amazon Web Services Uses Formal Methods"* (Newcombe et al., CACM 2015, referenced in [5]) and summarize in one paragraph: (a) how AWS relied on the *Small Scope Hypothesis*; (b) how TLA+ enabled optimizations in S3; and (c) why the team preferred automated TLC for initial design.
2. **AWS-Style Failure Experiment on `TwoPhase.tla`:**
   * Take `TwoPhase.tla` from Module 02 and add a realistic crash action: `TMCrash == tmState = "init" /\ tmState' = "crashed" /\ UNCHANGED ...` (the coordinator crashes before sending `Commit`/`Abort`).
   * Check in TLC what happens to the liveness property (`AllCommitIfNoAbort`): the protocol **blocks indefinitely** with RMs stuck in `"prepared"`! This demonstrates in practice why systems like DynamoDB require coordinator-fault-tolerant protocols (such as Paxos/Raft).

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub (includes *How Amazon Web Services Uses Formal Methods*, Newcombe et al., *Communications of the ACM*, 2015).

---

## Navigation

* **Top:** [Stage 08 Index](./README.md)
* **Previous:** [02 — Temporal Logic of Actions in TLA+ & TLC Model Checker](./02-tla-plus-and-tlc.md)
* **Next:** [04 — SPIN, Promela & Counterexample Debugging](./04-spin-promela-and-debugging.md)
