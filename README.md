# Weak Turing universality of elementary cellular automaton Rule 54

[Browse the Lean proof](lean/) · [Editable manuscript and figures](manuscript/) · [Ancillary checks](ancillary/)

[Read the paper (PDF)](Rule_54_Weak_Universality_Paper.pdf) · [Download the manuscript and full proof (ZIP)](Rule_54_Manuscript_and_Proof.zip) · [Download the Lean project (ZIP)](rule54_lean_formalization.zip) · [Verification log](verification-log.txt)

This manuscript presents a proof that synchronous elementary cellular automaton Rule 54 can simulate any binary Turing machine when the machine and its input are encoded between two fixed periodic backgrounds.

The central construction is a queue of stationary records. Deleting the head changes a moving packet's amplitude, which determines what gets written at the tail. The proof follows both possible outcomes and shows that each restores the read command for the next operation. Iterating the argument gives an unbounded computation on a single Rule 54 orbit.

**Status:** The manuscript has not undergone journal peer review. The result is weak universality; universality from a finite seed on a uniform blank background remains open. The manuscript discloses AI assistance.

## Files and verification

The source is available directly in this repository:

- [`lean/`](lean/) contains the complete Lean project, its pinned toolchain, verification scripts, certificate generators, and both collision-certificate files.
- [`manuscript/`](manuscript/) contains the editable LaTeX and figures, including the Python figure sources.
- [`ancillary/`](ancillary/) contains the separate period-count checks.

These files match the contents of the published archives byte for byte. The existing ZIP downloads remain available. Publishing the unpacked source does not change the proof or its trust assumptions.

The supplied verification log records a source rebuild with **Lean 4.23.0** and byte-for-byte regeneration of the certificates for all **28,314 collision identities**. This repository publishes those supplied artifacts; uploading them does not constitute a new independent verification run.

To verify a cloned checkout on 64-bit Linux, install the pinned Lean toolchain with `lean`, `lake`, and `leanc` on your executable search path, plus Python 3:

```sh
git clone https://github.com/SpectralOP/rule54.git
cd rule54/lean
python3 tools/verify.py --jobs 2
```

The project instructions are in [`lean/README.md`](lean/README.md). The same verification commands work after unpacking the standalone Lean ZIP and entering its project directory.

To regenerate the collision data with a C++17 compiler and compare it byte for byte:

```sh
python3 tools/make_arena.py regenerated
cmp BulkData/nodes.txt regenerated/nodes.txt
cmp BulkData/roots.txt regenerated/roots.txt
```

The proof entry point is [`lean/Rule54WeakUniversality.lean`](lean/Rule54WeakUniversality.lean). The manuscript describes the observer that recovers the simulated state and tape, and the two `native_decide` checks that rely on Lean's native compiler. The ancillary period-count check is separate from the universality theorem.

SHA-256 of the unmodified Lean archive:

```text
fd9f9788f83e44eed7aeaeeb96def5b605c2b98e2eba6e641b4618cd1fea3ef4
```

SHA-256 of the complete manuscript-and-proof ZIP:

```text
a21d42c4aeb538123dd032788f7e51c11704cced91053d61062ce3f56387adec
```

