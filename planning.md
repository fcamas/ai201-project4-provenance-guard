# Provenance Guard — Planning Document

## Architecture

### Submission Flow

```
POST /submit
   │
   ├─► [Signal 1] Groq LLM classifier
   │       Prompt: "Does this read as AI-generated or human-written?"
   │       Output: score 0.0–1.0 (higher = more AI-like)
   │
   ├─► [Signal 2] Stylometric heuristics (pure Python)
   │       Metrics: sentence-length variance, type-token ratio,
   │                punctuation density, avg sentence length
   │       Output: score 0.0–1.0 (higher = more AI-like)
   │
   ├─► [Confidence Scorer]
   │       Weighted average: 60% LLM + 40% stylometric
   │       Maps raw score → confidence + attribution label
   │
   ├─► [Transparency Label Generator]
   │       Maps score range → one of three label variants
   │
   ├─► [Audit Logger]
   │       Writes structured JSON entry (content_id, signals,
   │       combined score, timestamp, status)
   │
   └─► JSON response to caller
         content_id, attribution, confidence, label, signals
```

### Appeal Flow

```
POST /appeal  (content_id + creator_reasoning)
   │
   ├─► Look up content_id in audit store
   ├─► Update status: "classified" → "under_review"
   ├─► Append appeal entry to audit log
   └─► Return confirmation JSON
```

### Endpoints

| Method | Path     | Purpose                          |
|--------|----------|----------------------------------|
| POST   | /submit  | Accept content, run detection    |
| POST   | /appeal  | Contest a classification         |
| GET    | /log     | Read audit log (most recent N)   |

---

## Detection Signals

### Signal 1 — LLM Classifier (Groq, llama-3.3-70b-versatile)

**What it measures:** Holistic semantic and stylistic coherence.
The model reads the text the same way a human editor would — detecting
unnaturally even sentence rhythm, hedge-phrase clusters, formal vocabulary
in informal contexts, and structural patterns common in AI outputs.

**Output:** A float 0.0–1.0 returned via structured JSON from Groq.
The prompt instructs the model to respond only with
`{"ai_score": <float>}`. Values near 1.0 = confident AI; near 0.0 = confident human.

**Blind spot:** Creative writers who use formal or structured prose
(academic essays, legal analysis, technical writing) can look AI-generated
to a language model. Conversely, a low-quality AI output with typos and
informal phrasing may evade detection.

### Signal 2 — Stylometric Heuristics (pure Python)

**What it measures:** Measurable statistical properties of the text that
differ between AI and human writing. AI outputs tend toward uniformity;
human writing is more variable.

Four metrics:

1. **Sentence-length variance** — AI sentences cluster near a mean length.
   High variance signals human writing. We normalize: `1 - (variance / (variance + 50))`.
   Low result (variance absent) → pushes score toward AI.

2. **Type-token ratio (TTR)** — unique words / total words.
   Human writing is more lexically diverse. AI recycling of phrasing drives
   TTR down. We invert: `1 - TTR` so high score = more AI-like.

3. **Punctuation density** — em-dashes, ellipses, exclamation marks, and
   question marks per sentence. Human writers use these more expressively.
   Invert: `1 - min(density / 0.5, 1.0)`.

4. **Average sentence length** — AI often produces medium-length sentences
   (15–25 words). Very short or very long averages suggest human quirk.
   Score = `1 - abs(avg_len - 20) / 20` clamped to [0, 1].

**Combined stylometric score:** unweighted average of the four metrics.

**Output:** Float 0.0–1.0 (higher = more AI-like).

**Blind spot:** Short text (fewer than 5 sentences) gives unreliable
variance estimates. Non-native English speakers may produce uniform sentence
lengths not from AI generation but from language-learning patterns. A poet
using deliberately repetitive structure (anaphora) could score high.

---

## Uncertainty Representation

### Score Thresholds

| Score range   | Attribution     | Meaning                              |
|---------------|-----------------|--------------------------------------|
| ≥ 0.72        | `likely_ai`     | Strong AI signal across both detectors |
| 0.40 – 0.71   | `uncertain`     | Mixed signals; genuine ambiguity     |
| < 0.40        | `likely_human`  | Strong human signal across both      |

### What 0.6 means

A score of 0.6 falls in the uncertain band. It means the signals disagreed
or both returned middling results. The label will say so explicitly.
A 0.51 and a 0.69 both land in `uncertain` but the label text includes the
numeric confidence so a reader can see the difference.

### Why the threshold is not 0.5

A false positive (labeling a human as AI) is worse than a false negative on
a creative platform. Shifting the "likely AI" cutoff to 0.72 means we only
assert AI with higher evidence, reducing false positives at the cost of
some false negatives.

### Combining signals

```
confidence = (llm_score * 0.60) + (stylometric_score * 0.40)
```

The LLM signal gets more weight because it captures holistic semantic
patterns the heuristics miss. Stylometric features correct for cases where
the LLM is fooled by formal-but-human prose.

---

## Transparency Label Variants

These are the exact strings returned to the caller and displayed to users.

### High-confidence AI (score ≥ 0.72)

```
⚠️ Likely AI-Generated Content
Our analysis found strong patterns consistent with AI writing across
multiple signals (confidence: {score:.0%}). This does not mean the content
has no value — but readers should know it may not reflect the creator's
personal voice. If you are the creator and believe this is incorrect,
you can submit an appeal.
```

### High-confidence Human (score < 0.40)

```
✓ Likely Human-Written
Our analysis found patterns consistent with authentic human writing
(confidence: {score:.0%} human). This label is informational —
not a guarantee of authorship.
```

### Uncertain (0.40 ≤ score < 0.72)

```
? Origin Uncertain
Our signals produced mixed results for this content (confidence: {score:.0%}).
We cannot confidently classify it as AI-generated or human-written.
If you are the creator, you may submit an appeal to add context.
```

---

## Appeals Workflow

**Who can appeal:** Any creator_id that matches the original submission.
(In this prototype, creator_id is taken at face value; a real system would
require authentication.)

**What they provide:** `content_id` + `creator_reasoning` (free text, ≥ 10 chars).

**What happens on receipt:**
1. The in-memory appeals store is updated: `{content_id: {status, reasoning, appealed_at}}`.
2. A new audit-log entry is written with `event: "appeal"` and the reasoning.
3. The response includes `status: "under_review"` and a confirmation message.

**What a human reviewer would see:**
- GET /log filtered to entries with `event: "appeal"` or `status: "under_review"`
- The original classification (score, signals, label) alongside the creator's reasoning
- No automated re-classification is triggered

---

## Anticipated Edge Cases

1. **Non-native English writer with formal vocabulary and uniform sentence length.**
   Both signals may push toward `likely_ai` even though the writing is genuinely
   human. The confidence score will be high but the uncertainty band and appeal
   path exist precisely for this case.

2. **AI text that mimics a casual, error-prone human style** (deliberate typos,
   slang, short choppy sentences). The LLM signal may catch the semantic
   coherence; the stylometric signal will likely score it as human. The combined
   score will land in `uncertain`, which is the honest answer.

3. **Very short text (< 50 words / < 3 sentences).** Stylometric variance is
   unreliable on short samples. The system will still return a result but the
   label should carry a caveat. (Currently it does not; a known limitation.)

---

## AI Tool Plan

### M3 — Submission endpoint + Signal 1 (Groq)

**Spec sections provided:** Detection signals (Signal 1), Architecture diagram.
**Request:** Flask app skeleton with POST /submit stub + `groq_score()` function.
**Verification:** Call `groq_score()` directly with 3 test strings; inspect raw
output before wiring into the endpoint.

### M4 — Signal 2 + Confidence Scoring

**Spec sections provided:** Detection signals (Signal 2), Uncertainty representation.
**Request:** `stylometric_score()` function + `combine_scores()` weighting logic.
**Verification:** Test with clearly AI and clearly human samples; confirm scores
differ by ≥ 0.20 between extremes.

### M5 — Production layer

**Spec sections provided:** Transparency label variants, Appeals workflow, diagram.
**Request:** `build_label()` function + POST /appeal endpoint.
**Verification:** Submit inputs in all three score ranges; confirm all three label
variants are reachable. Test appeal via curl; verify GET /log shows updated status.

---

## Stretch Features (if pursued)

- [ ] Ensemble detection: add a 3rd signal (perplexity proxy via bigram entropy)
- [ ] Provenance certificate: `POST /verify` flow for "Verified Human" badge
- [ ] Analytics dashboard: `GET /analytics` with detection patterns and appeal rate
- [ ] Multi-modal: extend to image-caption metadata analysis
