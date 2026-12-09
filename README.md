# MemoryVerse

The Mind of the Slid Phi machine: memory that persists, seals, and
proves its own provenance. What was spoken stays spoken — timestamped,
crash-safe, and attributable.

| Part | Path | What it is |
|---|---|---|
| pmcp | `pmcp/` | Persistent Memory Core Processing: compute-in-persistent-memory runtime with a deterministic extent ISA, crash-safe journal, and Chamber-signed provenance. |
| json-chamber-sdk | `json-chamber-sdk/` | Chamber: JSON sealing with φ-split keyword shares. |
| remember | `remember/` | Voice-first memory journal: speak a memory, it's captured and timestamped; ask what you said, it answers. |

## Tests

Per part (no root gate yet): `remember/` —
`python -m pytest remember/tests/test_remember.py`;
`json-chamber-sdk/` — `python -m pytest json-chamber-sdk/json_chamber/test_aont.py`;
`pmcp/` — build and run `pmcp/tests/test_pmcp.c` per `pmcp/README`.

## Provenance

Fused from three repos with full history preserved (merge commits, not
squashes), all from `main`.

## Licenses

Mixed: each subdirectory keeps its own `LICENSE` and terms, which
govern that subdirectory. Nothing here is relicensed by the merge.
