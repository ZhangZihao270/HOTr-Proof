# HOTr-Proof

Verus formalization of the two-execution counterexample used in the HOTr
impossibility proof. The model captures the interaction between hybrid
consistency (H), local completion of weak operations (O), and strong-operation
transparency (T).

## What is verified

Two clients issue concurrent weak read-modify-writes on a register initially
containing `1`: `W1: x := x + 1` and `W2: x := 5x`. Both read `1` and complete
locally. The proof constructs two executions in which the first strong read
returns `5` and `2`, respectively. After the third replica fails, an independent
second reader cannot distinguish the surviving executions and returns the same
value in both. Under the model's assumptions, at least one execution violates H.

The main theorem is
[`original_hot_from_async_replication`](async_weak.rs), included through the
crate entry point [`hot.rs`](hot.rs). Verification checks the entire crate,
including the supporting lemmas, with `--no-cheating`.

## Run the proof

### 1. Install Verus

The tested versions are:

- Verus **0.2026.08.02.b677dd5**.
- Rust **1.97.1-x86_64-unknown-linux-gnu** for the Linux x86-64 release.

Install [rustup](https://rustup.rs/) if needed. Then, on a Linux x86-64 system
supported by the Verus release:

```sh
rustup toolchain install 1.97.1-x86_64-unknown-linux-gnu --profile minimal
mkdir -p "$HOME/.local/opt/verus-0.2026.08.02.b677dd5"
cd "$HOME/.local/opt/verus-0.2026.08.02.b677dd5"
curl -fL --retry 3 -o verus.zip \
  https://github.com/verus-lang/verus/releases/download/release/0.2026.08.02.b677dd5/verus-0.2026.08.02.b677dd5-x86-linux.zip
unzip verus.zip
export PATH="$PWD/verus-x86-linux:$PATH"
verus --version
```

Keep the extracted directory intact: the verifier needs its bundled libraries
and Z3. For other platforms, use the corresponding asset from the
[pinned release](https://github.com/verus-lang/verus/releases/tag/release/0.2026.08.02.b677dd5)
and follow the [official installation instructions](https://github.com/verus-lang/verus/blob/main/INSTALL.md).
If the binaries report a missing `GLIBC` version, use a compatible OS or build
Verus from the pinned source version; that is an environment issue, not a proof
verification failure.

### 2. Clone and verify

```sh
git clone https://github.com/ZhangZihao270/HOTr-Proof.git
cd HOTr-Proof
./verify.sh
```

If Verus is not on `PATH`, specify its executable explicitly:

```sh
VERUS=/absolute/path/to/verus ./verify.sh
```

The script runs:

```sh
verus --crate-type lib --no-cheating hot.rs
```

A successful run exits with status `0`. The complete run on December 7, 2026
reported:

```text
verification results:: 134 verified, 0 errors
```

The run took about 36 seconds and used about 0.9 GiB of peak memory on the
tested Linux host. That host used a compatibility launcher for its older glibc,
with the same Verus version and `--no-cheating` verification command. Runtime
varies with hardware and load.

This is a verification artifact, not an executable replicated service; no
server deployment or benchmark workload is needed.

## Source layout

| File | Purpose |
| --- | --- |
| `hot.rs` | Crate entry point and register-history lemmas |
| `async_weak.rs` | Asynchronous weak replication and the end-to-end theorem |
| `network.rs` | Network, replica state, and message delivery |
| `strong_model.rs` | Strong-protocol and storage model |
| `read_service.rs` | Read invocation, quorum service, and progress |
| `history.rs` | Operation histories, ordering, and the functional T property |
| `weak_replication.rs` | Weak writes and asynchronous propagation |
| `fork_proof.rs` | Construction and comparison of the two executions |

## Model and scope

The result is conditional on the theorem's explicit assumptions: the hybrid
strong-read assumption A, a functional interpretation of T, and a
weak-replication interface that allows either concurrent write to be applied
and made visible first at the third replica while competing writes and
branch-dependent feedback are delayed. Ordinary background exchanges and
acknowledgments are allowed. Eventual asynchronous storage alone is not proved
to imply this selective visibility.

The proof quantifies over deterministic handlers in the formalized
three-replica register interface. It does not establish that every SMR protocol
can be represented in this interface, or mechanically verify the extension to
arbitrary replica counts. The exact assumptions appear in the `requires`
clause of `original_hot_from_async_replication` and its referenced predicates.

## Provenance and license

The Rust proof files and verification command are extracted unchanged from
[`hybrid-consistency/formal/verus`](https://github.com/ZhangZihao270/hybrid-consistency/tree/0abe9be9752f9404630c3a37ceb18556be8f0219/formal/verus)
at commit `0abe9be9752f9404630c3a37ceb18556be8f0219`.
This repository separates the proof from the protocol implementations and
experimental artifacts. The source repository's MIT license is retained in
[`LICENSE`](LICENSE).
