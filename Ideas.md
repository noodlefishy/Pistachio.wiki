
Some fun ideas I was thinking about for the project's kernel (Maybe to be named L4::hazelnut).


### 1) Core Transfer & Scheduling Fast-Paths

#### 1.1) Direct Register Rendezvous

Small payloads bypass kernel heap allocations completely by copying message words directly between physical CPU
registers (`r3`–`r5`) and target PCBs upon synchronous pairing.

$$(\text{r3}, \text{r4}, \text{r5})_{\text{Target}} \leftarrow (\text{r3}, \text{r4}, \text{r5})_{\text{Caller}}, \quad \Delta \text{Heap}_{\text{kernel}} = 0$$

#### 1.2) Time-Slice Donation ("Passing the Baton")

To eliminate round-robin queuing latency during synchronous IPC, the caller lends its remaining timer quantum directly
to the target service and receives the leftover ticks immediately upon reply.

$$Q_{\text{Server}} \leftarrow Q_{\text{Client}}, \quad Q_{\text{Client}}' \leftarrow Q_{\text{Server}}^{\text{rem}} \quad (\text{Bypasses ReadyQueue})$$

#### 1.3 Dual-Window Memory: Shared Airlocks & Memory Gifting

Giving the CPU a secondary window (`pbr1` / `plr1`) enables both continuous shared channels and exclusive zero-copy
ownership transfers using the same hardware latches:

* **Shared Memory Airlocks:** Both processes map `pbr1`/`plr1` to the same physical chunk concurrently, eliminating
  kernel mediation on data reads/writes.
  $$\text{Window}_1 (P) = \text{Window}_1 (\text{FS}) = [\text{pbr}_1, \; \text{plr}_1]$$

* **Memory Gifting ("Hot Potato"):** Moves exclusive ownership of a memory parcel from sender to receiver in two
  register writes, preventing copies and race conditions.
  $$\text{Window}_1 (\text{FS}) \leftarrow \text{Window}_1 (P), \quad \text{Window}_1 (P) \leftarrow \varnothing$$

| Window Mode        |       `P` Access        | `FS` Access | Ideal Use Case                                       |
|:-------------------|:-----------------------:|:-----------:|:-----------------------------------------------------|
| **Shared Airlock** |       Read/Write        | Read/Write  | Continuous `io_uring` rings and `stdout` streams     |
| **Memory Gifting** | Revoked ($\varnothing$) |  Exclusive  | One-off bulk frames, disk sectors, or sprite buffers |

---

### 2. Batching & Speculative Execution

#### 2.1 Compound IPC Queues (`io_uring`)

Clients push multiple dependent requests into a shared Submission Queue (`SQ`) and notify the kernel with a single
doorbell trap, eliminating per-operation privilege switches.

$$\text{SQ} = [\text{op}_1, \text{op}_2, \dots, \text{op}_N] \implies \text{Traps} = 1$$

#### 2.2 Cascading Optimistic Speculation

Client (`P`) and server (`FS`) checkpoint state (8 registers / Inode record), predict success, and execute ahead
concurrently with DMA hardware. External I/O blocks at a Commit Barrier until completion; errors trigger rollback.

$$\text{State}_0 \xrightarrow{\text{Checkpoint}} \text{State}_{\text{spec}} \xrightarrow{\text{Error}} \text{State}_0$$

#### 2.3 Kernel Memoization

Read-only, idempotent IPC queries are cached inside an 8-slot supervisory lookup table keyed by target PID and payload
registers. Cache hits return immediately without waking the server.

$$\text{Cache}[h (\text{PID}, \text{r3}, \text{r4}, \text{r5})] \mapsto (\text{r3}', \text{r4}', \text{r5}')$$

---

### 3. Runtime Kernel Code Synthesis (JIT)

#### 3.1 Branchless Kernel Route Synthesis

Unused Vector Table entries (`0x0010`–`0x002F`) act as dynamic fast-path portals. At channel setup, the kernel emits a
straight-line machine code stub with `PCB` addresses, `pbr`, and `plr` baked into `movi` constants—eliminating loops and
`beq` checks.

$$\text{Vector}_{16..47} \mapsto [\text{movi} + \text{sw} + \text{RTI}], \quad \text{Branches} = 0$$

#### 3.2 Kernel-Injected Sub-Subroutines

Tasks register small Ink filters directly inside Ring 0 interrupt handlers (`IRQ_CONS`, `IRQ_NET`) to drop irrelevant
events without waking userland. The kernel verifier rejects unsafe operations statically before execution:

$$\forall w \in \text{Hook}: \; w \notin \{\text{syscall}, \; \text{backward } \text{beq}, \; \text{write } r_6 / r_7\}$$