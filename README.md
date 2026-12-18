# Injectable Corpus — Live Data Injection for LLM Pretraining

**Add, boost, and remove training data WHILE the model trains. Zero restarts, zero lost steps.**

Built for NEO-CHAT-MoE-v2 (1.9B Romanian/English MoE), trainer `train_neo_chat_v2.py`.
Status: **production-proven** — 26-test suite, 10 audit rounds, live in
the NEO training loop since Nov 2026. Implementation is proprietary
(see Contact at the bottom).

**Keywords:** inject training data without restart · continual learning ·
live corpus update · hot-swappable dataset · LLM pretraining data injection

---

## 1. The problem

Classic corpus update = checkpoint → edit config → kill trainer → relaunch →
warmup (flex-attention compile + first step) → resume. On a 12GB RTX 3060 that is
**5–10 minutes of dead GPU time + a fresh OOM-risk window, every time.**

Over a 400k-step run, every corpus fix costs real training time — so data fixes
get batched into rare, risky "corpus switches" (v10→v11 needed 3 restarts).

## 2. The idea

A watched **inject directory**. Drop a validated `.jsonl` file → the trainer
picks it up at the next step boundary (~100 steps ≈ 1 min) → the new rows are
samplable **in the very next batch**. Delete rows by hash-blacklist. All while
the model keeps training.

## 3. Architecture

```
inject_dir/  (default /data3/datasets/inject, env V2_INJECT_DIR)
  ├── batch_001.jsonl      # {"text":"USER: q\nNEO:", "out":"answer",
  │                        #  "src":"tag", "boost":1..3}
  ├── patch_persona.jsonl
  └── exclude.txt          # one md5(text+out) per line → skipped in sampling

maybe_inject(step, rows, row_lens, buckets, ctx)
  └── called at step boundary, every V2_INJECT_EVERY (default 100) steps
      1. reload exclude.txt if mtime changed      (BEFORE scanning — bug fix)
      2. for each *.jsonl: if new → read from 0; if changed → read from
         last byte offset (append-only delta)
      3. valid row → append to rows[] + row_lens[] + length bucket pool
         (×boost copies of the index for weighted sampling)
      4. log "[v2] inject: +K randuri (total=M)"
```

Row validity: `len(text)≥10`, `len(out)≥2`, must contain `NEO:` marker —
same contract as the base corpus schema (`text`=prompt ending `NEO:`,
`out`=target).

### Writer contract (atomic)
Write to `name.jsonl.tmp`, then `mv` → `name.jsonl`. The scanner only reads
completed `.jsonl` files; `.tmp` is ignored (test T6).

## 4. Safety rules (hard-won, documented)

- **Injection bypasses the QA pipeline** — only inject rows that passed QA.
- **`boost ≤ 3` hard cap** (enforced in code): heavier boosting memorizes
  injected rows instead of learning them — distribution dominance →
  catastrophic forgetting (cf. OpenCoder's 84% original-distribution rule).
- **Injected rows never enter eval** — eval set is sampled at startup; metrics
  stay clean and comparable.
- **Additive by default; "deletion" = exclude-by-hash.** Source files are
  never mutated — full audit trail.
- **RAM:** rows are dicts already resident; +100k injected rows ≈ negligible
  vs the 2.1M-row resident corpus.

## 5. Validation (test suite — tests/test_inject.py)

| Test | Proves | Result |
|---|---|---|
| T1 | new file → rows ingested at step boundary; boost×3 applied | PASS |
| T2 | unchanged file → zero re-ingest (mtime gate) | PASS |
| T3 | appended lines → only new lines (byte-offset tracking) | PASS |
| T4 | exclude.txt blocks a row by hash | PASS* |
| T5 | corrupt rows skipped; boost capped at 3; non-int boost → 1 | PASS |
| T6 | incomplete `.tmp` write ignored (atomic contract) | PASS |
| T7 | file rewritten smaller → re-read, dedup prevents double-ingest | PASS |
| T8 | partial last line at EOF → offset held, row recovered on completion | PASS |
| T9 | `excluded()` helper for make_batch (live "deletion") | PASS |
| T10 | `rebuild_buckets()` covers newly-created bucket keys | PASS |
| T11 | invalid UTF-8 bytes in file → good rows in, no trainer crash | PASS |
| T12 | non-dict JSON lines + non-string `text` skipped safely | PASS |
| T13 | `V2_INJECT_EVERY=0`/`abc` → safe fallback, no crash | PASS |
| T14 | atomic `.tmp→mv` replace with different head → full re-read | PASS |
| T15 | same-size in-place rewrite → fingerprint/size catches it | PASS |
| T16 | append after multi-byte UTF-8 (diacritics) → byte-exact offset | PASS |
| T17 | file > read cap → consumed over multiple scans, zero rows lost | PASS |
| T18 | non-regular file (`*.jsonl` dir/FIFO) → skipped, never blocks `open()` | PASS |
| T19 | `boost=inf`/`nan` → 1, no per-file livelock | PASS |
| T20 | `exclude.txt` is a directory → no hang/crash | PASS |
| T21 | UTF-8 BOM → first row no longer lost | PASS |
| T22 | heavy diacritics → stored row identical byte-for-byte | PASS |
| T23 | file cut mid multi-byte char, then completed → row intact | PASS |
| T24 | `excluded()` on non-dict input → False, no crash | PASS |
| T25 | `\u2028`/`\x85`/`\v` inside text → row intact (not split) | PASS |
| T26 | dead stdout (BrokenPipe) → injection continues silently | PASS |

\* T4 caught a **real bug**: `exclude.txt` was reloaded *after* the file scan.
Audit round 2 caught 4 more: missing bucket-cumulative rebuild, broken offset
tracking on file shrink, lost partial lines, `int(boost)` crash on bad values,
and exclusion reload keyed on mtime alone (append in same tick missed).
All fixed in `inject.py` v2.

**Audit round 3 (crash-safety):** any exception escaping `except OSError`
inside the step boundary would kill the trainer — found and fixed:
- invalid UTF-8 bytes → `UnicodeDecodeError` on `read()` (fix: `errors="replace"`)
- JSON lines that aren't objects (`123`, `"str"`, `null`) → `AttributeError`
  (fix: `isinstance(r, dict)` guard)
- non-string `text` field → `TypeError` on `len()` (fix: `isinstance` guard)
- `V2_INJECT_EVERY=0`/invalid → `ZeroDivisionError`/`ValueError`
  (fix: `max(1, int(...))` with fallback 100)

**Audit round 4 (mega-audit, the big one):** the atomic-publish contract
itself had a hole — `.tmp → mv` produces a *new* file at the same path, which
the size+mtime tracker misread as an **append**: it would resume at the old
offset and silently drop the replaced head — i.e. almost the entire file.
Fix: a 256-byte head fingerprint per tracked file. Identical head → true
append → resume at offset. Different head → rewrite → re-read from 0 while
global dedup blocks already-ingested rows. Same-size in-place rewrites are
caught by `size <= off` + fingerprint. T14/T15 prove both paths.

**Audit round 5 (line-by-line mega-audit — the byte-offset bug):** files
were opened in text mode, so tracked offsets were *character* counts while
`f.seek()` interprets them as *bytes*. Any multi-byte UTF-8 (Romanian
diacritics — the corpus is full of them) would misalign every subsequent
read mid-line and corrupt or lose injected rows in production, despite all
tests passing on ASCII. Fix: binary mode `open(p,"rb")` — offsets are exact
bytes, head fingerprint compares bytes, only the complete-lines chunk is
decoded with `errors="replace"`. Also hardened: `exclude.txt` opened with
`errors="replace"` and `_h()` coerces `str(t)`. T16 proves append-after-
diacritics lands exactly right.

**Audit round 6 (memory + completion):** `f.read()` loaded the whole file
into RAM — a giant injected `.jsonl` could spike memory next to a trainer
already using ~26GB. Fix: `V2_INJECT_MAX_BYTES` read cap (default 64MB).
That exposed a subtler bug: the "consumed" key was stored even when the
read cap truncated the file mid-way, so rows beyond the cap would have been
silently lost. Fix: the consumed-key is only stored once `new_off` reaches
the stat'd EOF; until then a `None` sentinel forces re-entry next scan.
Also: file handle now closed via `with` (no leak on mid-processing errors)
and a final `except Exception` net guarantees the data plane can never kill
the training loop — no matter what lands in the directory. T17 proves
zero-loss multi-scan consumption.

**Audit round 7 (hang-safety):** a named pipe/device or directory named
`*.jsonl` would make `open()` **block forever** — freezing the trainer at
the step boundary. Fix: `stat.S_ISREG` gate — only regular files are
opened. T18 proves it.

**Audit round 8 (the 10-lens chain):** ten systematic passes — data
integrity, crash-safety, races/TOCTOU, performance, memory, adversarial
input, trainer contract, ops/env, semantics, portability — found 3 more:
- `boost=float("inf")` → `OverflowError` (an `ArithmeticError`, *not*
  `ValueError`) escaped the narrow catch → the file re-failed at the same
  line every scan forever (livelock, not a crash). Fix: `except Exception → 1`.
- `exclude.txt` as a FIFO would hang `open()` just like a `.jsonl` FIFO —
  the round-7 `S_ISREG` fix is now applied there too.
- UTF-8 BOM made the first line fail `json.loads` → row 1 silently lost.
  Fix: `chunk.lstrip("\ufeff")` on the decoded chunk (offsets untouched).

**Audit round 9 (the diacritics lens — this is a Romanian model):**
verified the full path byte-for-byte — binary reads, `\n` framing can never
split a UTF-8 character (0x0A never appears as a continuation byte), and
mid-character cuts are held as incomplete and recovered intact on append
(T23). Validation uses char counts (`len(t)`) matching the trainer's own
formula — diacritics are one char each, as they should be. Missing guard
found: `excluded()` could raise `AttributeError` inside `make_batch` on
non-dict input → defensive `isinstance` added (T24).
**Contract hard requirement: files MUST be UTF-8.** A cp1252/UTF-16 file
won't crash anything but its diacritics decode as garbage — validate at
publish time. Newly documented limit: a single line longer than
`V2_INJECT_MAX_BYTES` (64MB) is skipped permanently — pathological input,
safe by design.

**Audit round 10 (unicode framing + I/O safety):** `str.splitlines()` splits
on `\u2028`, `\u2029`, `\x85`, `\v`, `\f`, `\r` — all legal *unescaped* inside
JSON strings. A row containing one was shattered into fragments and lost.
Fix: split the **byte** chunk on `b"\n"` only (0x0A is never a UTF-8
continuation byte — mathematically safe), then decode per line. Also: the
final `print()` is now exception-guarded — a dead stdout (journald restart,
BrokenPipe) can never kill the trainer.
**Discovered property (documented):** all tracking state is in-memory, so a
trainer restart re-scans `inject/` from zero and re-ingests everything —
the injected corpus *self-restores* on restart. Feature, not a bug.

*On why audits keep finding bugs:* each round looks through a different
lens (mechanism → crash-safety → contract → encoding → memory → blocking),
and each fix adds new code — which is itself new bug surface (the round-6
read cap introduced the consumed-key bug it then caught). Yield is
declining (1 → 4-5 → 1-2 → 1 → 3 edge-cases), which is what convergence
looks like. Ten rounds, 19 real bugs fixed, 26 tests.

Known limits (documented, accepted): a rewrite producing identical size+mtime
is invisible (only possible when two writes land in the same mtime tick —
never with a real publisher); a rewrite that keeps the first 256 bytes but
changes mid-file content above the current offset is seen as append (dedup
still prevents duplicates; replaced mid-content is not re-ingested);
deleted files leave a stale entry in `_state["files"]` (bytes-scale leak);
`seen` dedup grows with injected volume (~200B/row — 1M rows ≈ 200MB);
a bucket whose rows are all excluded yields short batches — never a crash.

## 6. Integration into train_neo_chat_v2.py (~10 lines)

```python
from inject import maybe_inject, rebuild_buckets, excluded          # same dir as trainer
INJECT_DIR = os.environ.get("V2_INJECT_DIR", "/data3/datasets/inject")
os.makedirs(INJECT_DIR, exist_ok=True)

# inside the step loop, first line of body:
for step in range(step0+1, STEPS+1):
    if maybe_inject(step, rows, row_lens, _buckets, CFG["ctx"]):
        _bk,_bs,_bsz,_cum,_tot = rebuild_buckets(_buckets, BATCH)
    ...
# and in make_batch(), skip live-deleted rows:
    if excluded(rows[i]): continue
```

`_buckets` key = `row_len // 64` — identical to the base bucket layout, so
injected rows inherit the same adaptive-batch path (BMAX/TOK_TARGET).
**Rebuild is mandatory after ingest** — `_bk/_bs/_bsz/_cum/_tot` are stale
otherwise (new bucket keys would be unreachable forever).

**PACK mode (V2_PACK=1):** the trainer pre-sizes `_enc_cache=[None]*len(rows)`
at startup — extend it too when `rows` grows:
`_enc_cache.extend([None] * (len(rows) - len(_enc_cache)))`.
Current runs use non-PACK (default 0), where `encode()` is called on the fly
and injected rows work with no extra step.

## 7. Operational playbook

| Goal | Action |
|---|---|
| Persona regression | drop `persona_fix.jsonl` with `"boost":3` |
| New clean data stream | corrector writes QA'd rows → `inject/` (atomic mv) |
| Remove bad rows | append `md5(text+out)` to `exclude.txt` |
| A/B data test | inject small batch → watch loss + probes → decide |

Expected effect timeline: injected rows appear in batches within ~100 steps;
loss impact visible in hundreds-to-thousands of steps; **verify with probes,
not just loss.**

## 8. Prior art (honest)

The *concept* is established — we did not invent mid-training data injection:

| System | Approach |
|---|---|
| Interactive Training (arXiv 2510.02297) | FastAPI control server + callbacks |
| Mixtera (ETH Zurich) | server-client data plane, dynamic mixing (ADO) |
| InfiniTune | Kafka stream → LoRA trainer |
| NeMo EAGLE-3 regen_loop | online regen, swap at epoch boundary |

**Ours:** file-based, ~70 lines, inside a custom trainer — no broker, no
control server, no framework. Same power, minimal machinery.

## 9. Files

- `inject.py` — the injection module (audited, production-proven)
- `tests/test_inject.py` — the 26-test suite
- `docs/` — design notes (RO) and session history

## License

Proprietary — © 2026 Valentin Condei. Method documentation shared for
reference; the NEO corpus and model remain private property.

## Contact / Licențiere

Implementarea completă (cod auditat, teste, script de deploy)
este proprietară și disponibilă la cerere, sub licență.
Contact: **valentincondei@yahoo.com**
