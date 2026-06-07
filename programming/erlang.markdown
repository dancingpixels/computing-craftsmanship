# Erlang

This study plan takes you from "Hello World" to building fault-tolerant distributed systems using **only** free and open-source materials.

### Phase 1: The Novice

**Goal:** Master the syntax, recursion, and the unique "functional" mindset of Erlang before touching concurrency.

**Curriculum:**

1. **Read:** *Learn You Some Erlang for Great Good!* (LYSE) by Fred Hebert.
   - **Focus:** Chapters 1–10 (Starting Out to Functionally Solving Problems).
   - **Why:** This is the gold standard free resource. It’s funny, clear, and comprehensive.
2. **Practice:** **Exercism.org** (Erlang Track).
   - **Action:** Complete the first 10 "easy" exercises.
   - **Why:** You need muscle memory for pattern matching and tail recursion.
3. **Watch:** **University of Kent Erlang Master Class I** (Available on YouTube).
   - **Teacher:** Simon Thompson.
   - **Focus:** Functional programming concepts.

**Project: The Polish Notation Calculator**

- **Brief:** Build a command-line calculator that takes a string of Reverse Polish Notation (e.g., `"10 4 3 + 2 * -"`) and evaluates it.
- **Key Skills:** String parsing, recursive list processing, accumulators.
- **Constraint:** Do not use regular expressions. Use pure recursion.

------

### Phase 2: The Apprentice

**Goal:** Understand the Actor Model. This is the "Aha!" moment where you stop writing sequential code and start spawning processes.

**Curriculum:**

1. **Read:** *Learn You Some Erlang* (Chapters 11–14).
   - **Focus:** The `spawn`, `send`, and `receive` primitives.
2. **Read:** **Joe Armstrong’s PhD Thesis** (Search: "Making reliable distributed systems in the presence of software errors").
   - **Focus:** You don't need to read the whole thing, but read the introduction to understand the *philosophy* of "Let it Crash."
3. **Watch:** **Erlang Master Class II: Concurrency** (YouTube).
   - **Teacher:** Joe Armstrong (The creator of Erlang).
   - **Value:** Watching Joe explain message passing is invaluable.

**Project: The Ring Benchmark**

- **Brief:** Create a program that spawns `N` processes in a ring. Send a message to the first one, have it pass to the second, etc., until it returns to the start. Do this `M` times.
- **Goal:** Try to spawn 100,000 processes.
- **Key Skills:** Process spawning (`spawn/1`), Message passing (`!`), Tail recursion with state.

------

### Phase 3: The Journeyman

**Goal:** OTP (Open Telecom Platform). You will stop writing raw `spawn` functions and start using the battle-tested frameworks (`GenServer`, `Supervisor`).

**Curriculum:**

1. **Read:** *Adopting Erlang* (Free online book by Fred Hebert & Tristan Sloughter).
   - **Focus:** Part I and II (Concept & Development).
   - **Why:** This bridges the gap between "learning the language" and "writing production software."
2. **Reference:** *Erlang/OTP System Documentation* (Official Site).
   - **Focus:** Read the "Design Principles" User's Guide, specifically regarding `gen_server` and `supervisor`.

**Project: TCP Chat Server (The Classic)**

- **Brief:** Build a chat server using `gen_tcp`.
- **Requirements:**
  - Allow multiple clients to connect via telnet (`telnet localhost 8080`).
  - When user A types something, users B and C see it.
  - **Strict Rule:** Use `gen_server` for the client state handling. Use a `supervisor` to restart the listener if it crashes.
- **Key Skills:** `gen_server`, `gen_tcp`, Binary pattern matching, Supervisors.

------

### Phase 4: The Expert

**Goal:** Operational excellence. Writing code is easy; keeping it running when things break is hard.

**Curriculum:**

1. **Read:** *Erlang in Anger* (Free PDF by Fred Hebert).
   - **Focus:** This is arguably the most important advanced Erlang book. It teaches you how to debug running systems, trace processes, and understand memory fragmentation.
2. **Study Source Code:**
   - **Cowboy** (GitHub): Look at how a modern HTTP server is structured.
   - **Ranch** (GitHub): deeply understand how TCP acceptors are pooled.

**Project: Distributed Key-Value Store**

- **Brief:** Build a simplified clone of Dynamo or Redis Cluster.
- **Requirements:**
  - Nodes must connect to each other (`net_kernel:connect_node/1`).
  - Data should be replicated across at least 2 nodes.
  - If you kill one node, the data must still be retrievable from the other.
- **Key Skills:** Distributed Erlang, CAP theorem practicals, `net_adm`, `global` name registration.

------

### Phase 5: Mastery (Continuous)

**Goal:** Contribute to the ecosystem and understand the BEAM VM internals.

**Curriculum:**

- **The BEAM Book:** (Search: "The BEAM Book GitHub"). An open-source attempt to document the internals of the Erlang VM.
- **Code Contribution:**
  - **Beginner-friendly Open Source:** Look for "good first issue" tags on **Exercism’s Erlang track repo** or the **Erlang/OTP** repository itself (documentation fixes count).
  - **Intermediate Open Source:** **Zotonic** (CMS) or **VerneMQ** (MQTT Broker).

**Mastery Challenge: Implement Raft**

- **Brief:** Implement the **Raft Consensus Algorithm** from scratch in Erlang.
- **Why:** This requires absolute mastery of timeouts, state machines, and message handling. It is the ultimate test of a distributed systems engineer.
- **Reference:** Search for "Raft paper pdf" (In Search of an Understandable Consensus Algorithm).

 
