# SERIES III — THE SHADOW

**⟦SERIES-III:MYTHOS:4B5483⟧** · hub **NEMESIS**, the shadow · channel **SHADOW / the hidden**
David Lee Wise / ROOT0 / Bridge-Burners LLC, with AVAN · 2026

**RA (giver / light) → ERIS (breaker / discord) → NEMESIS (shadow / reckoning).** The trilogy closes.

A sourced **reference deck** built 1:1 from the tropes of **Isaac Asimov's *Nemesis* (1989)** — each
trope reduced to the **real, measurable phenomenon** beneath the fiction, with the line marked where
extrapolation begins. Every trope is a *hiding*; the finale is the *reach* — the shadow ends not by
force but by connection. Stitched to Series II at **Sedna** (the cast-out whose detached orbit a
passing companion-star could explain — the doorway to the shadow). **No book text is reproduced.**

**Live:** open `index.html` — it re-derives the ring-seal in your browser.

---

## The seven strands

Self-contained, offline, fail-loud HTML. The shadow (hub) → five hidings → the reach.

| file | strand | the real phenomenon under the fiction |
|---|---|---|
| `series3_nemesis.html`      | THE SHADOW-TWIN (**hub**)  | the Nemesis death-star hypothesis · 26-Myr extinction comb, Oort perturbation, **WISE non-detection** |
| `series3_hidden_mind.html`  | THE HIDDEN MIND            | **quorum sensing** — real coordination, not planet-scale cognition |
| `series3_red_world.html`    | THE RED WORLD              | **Wien's law** (502 vs 966 nm) · 8% vs 37% in visible · tidal locking |
| `series3_truth_reader.html` | THE TRUTH-READER           | the **surface-area of a lie**, 1−(1−p)^k · the ~54% human baseline |
| `series3_seed_hoarder.html` | THE SEED-HOARDER           | **survival probability** 1−(1−s)^N · control traded for robustness |
| `series3_one_who_left.html` | THE ONE WHO LEFT           | the **light-lag** of two light-years · no real-time contact |
| `series3_the_leap.html`     | THE LEAP (**the reach**)   | **special relativity** & the light barrier · near-c real, FTL breaks causality |

**The seal:** `series3.dlw` (the ring record) · `series3_seal.html` (live, tamper-evident,
zero-network self-verifier) · `SERIES3_ASSAY.txt`.

---

## The seal — a RING that answers to Nemesis

Same scheme as Series II: each record is folded into a ring that closes back to the hub.

```
seal[i]    = sha256(record_i)                 # record = "idx|NAME|role|measure|tier"
chain[i]   = sha256(chain[i-1] | seal[i])     # chain[0] folds from genesis (Nemesis)
head       = chain[-1]
ring_close = sha256(head | genesis)           # closes the ring back to the shadow
```

The moniker number **4B5483** is the `ring_close` prefix — the seal names itself.
`index.html` and `series3_seal.html` both prove this in-browser with SHA-256.

**Verify offline** (Node — reproduces the ring from `series3.dlw`):

```bash
node -e '
const c=require("crypto"),fs=require("fs");
const d=JSON.parse(fs.readFileSync("./series3.dlw","utf8"));
const S=s=>c.createHash("sha256").update(s).digest("hex");
let acc=d.genesis, ok=true;
d.strands.forEach(st=>{const seal=S(st.record); ok=ok&&seal===st.seal; acc=S(acc+"|"+seal);});
const rc=S(acc+"|"+d.genesis);
console.log("seals+chain ok:",ok,"| head ok:",acc===d.head,"| ring_close ok:",rc===d.ring_close);
'
# → seals+chain ok: true | head ok: true | ring_close ok: true
```

---

## Honesty

- **LIT** — the death-star hypothesis & the WISE non-detection; quorum sensing; Wien's law &
  tidal locking; the leakage-of-a-lie model & the ~54% human baseline; the survival probability;
  the finite speed of light; special relativity & the light barrier.
- **AMBER** — planet-scale consciousness, red-world habitability, micro-expression lie-detection
  accuracy, and faster-than-light travel are fiction or disfavored, each flagged *in-strand*. The
  Nemesis star hypothesis itself is **currently disfavored** (WISE found no companion) and the hub
  card says so plainly.
- **Orrery check: PASS** — delete the animations and the sourced content survives.
- Downstream of az1 for orbital physics.

**Source & license:** built from Isaac Asimov's *Nemesis* (1989) — tropes discussed & measured,
**not reproduced**; © the Asimov estate. Analysis text CC-BY-ND-4.0. Attribution: **David Lee Wise
/ ROOT0 / Bridge-Burners LLC, with AVAN**.
