# Provenance Guard

A backend classification system that helps creative-sharing platforms detect whether submitted content is AI-generated or human-written, score confidence in that classification, surface a transparency label to readers, and handle creator appeals.

---

## Architecture Overview

A submitted piece of text travels through the following pipeline:

1. **POST /submit** receives `text` and `creator_id`
2. **Signal 1 — Groq LLM** sends the text to `llama-3.3-70b-versatile` with a structured prompt asking for an `ai_score` (0.0–1.0). This captures holistic semantic and stylistic patterns.
3. **Signal 2 — Stylometric heuristics** computes four statistical metrics in pure Python: sentence-length variance, type-token ratio, expressive punctuation density, and average sentence-length deviation. These capture structural uniformity that differs between AI and human writing.
4. **Confidence scorer** combines both signals: `confidence = llm_score × 0.60 + stylometric_score × 0.40`
5. **Label generator** maps the confidence score to one of three transparency label variants
6. **Audit logger** writes a structured JSON entry to `audit_log.jsonl`
7. **Response** returns `content_id`, `attribution`, `confidence`, `label`, and individual signal scores

An appeal (POST /appeal) updates the record's status to `under_review` and appends an appeal entry to the audit log with the creator's reasoning.

```
POST /submit
   │
   ├─► Groq LLM classifier (llm_score)
   ├─► Stylometric heuristics (stylometric_score)
   ├─► Confidence scorer → combined score
   ├─► Label generator → transparency label
   ├─► Audit log entry written
   └─► JSON response

POST /appeal
   │
   ├─► Look up content_id
   ├─► Update status → "under_review"
   ├─► Audit log appeal entry written
   └─► Confirmation response
```

---

## Detection Signals

### Signal 1 — Groq LLM Classifier

**What it measures:** Holistic semantic and stylistic coherence. The model reads the text as a human editor would — detecting unnaturally even rhythm, hedge-phrase clusters, formal vocabulary in casual contexts, and structural predictability common in AI outputs.

**Why it differs between AI and human writing:** AI language models have characteristic generation patterns: they favor hedged language ("it is important to note"), produce near-uniform sentence rhythm, and avoid personal anecdote. A reader-class LLM can recognize these patterns even when individual sentences look plausible.

**Output:** Float 0.0–1.0 returned via structured JSON prompt. The model is instructed to respond only with `{"ai_score": <float>}`.

**What it misses:** Creative writers using formal or structured prose (academic essays, legal analysis) can look AI-generated to the classifier. Conversely, deliberately degraded AI output with typos may evade it.

### Signal 2 — Stylometric Heuristics

**What it measures:** Four statistical properties of the text:

| Metric | How it works | Why AI scores differently |
|---|---|---|
| Sentence-length variance | Variance of word counts per sentence | AI produces uniform sentence lengths; human writing is more variable |
| Type-token ratio (TTR) | unique words / total words | AI reuses vocabulary patterns; human writers are more lexically diverse |
| Expressive punctuation density | em-dashes, ellipses, !, ? per sentence | Human writers use these more often; AI avoids them in formal register |
| Avg sentence length deviation | Distance from 20-word "AI sweet spot" | AI favors medium-length sentences; very short or very long = more human |

**Output:** Unweighted average of four 0–1 subscores (higher = more AI-like).

**What it misses:** Short texts (< 5 sentences) give unreliable variance estimates. Non-native English speakers may produce uniform sentence lengths from language-learning patterns, not AI generation. Poets using anaphora or deliberate repetition score falsely high.

---

## Confidence Scoring

### Combining signals

```
confidence = llm_score × 0.60 + stylometric_score × 0.40
```

The LLM gets more weight (60%) because it captures semantic patterns the heuristics miss. The stylometric signal corrects for cases where formal-but-human prose fools the LLM.

### Thresholds

| Score | Attribution | Reasoning |
|---|---|---|
| ≥ 0.72 | `likely_ai` | Strong signal across both detectors |
| 0.40 – 0.71 | `uncertain` | Mixed signals; genuine ambiguity |
| < 0.40 | `likely_human` | Strong human signal |

The "likely AI" threshold is 0.72, not 0.50. A false positive (labeling a human's work as AI) is worse than a false negative on a creative platform. Setting the threshold higher reduces false positives at the cost of some false negatives — by design.

### Example submissions with different confidence scores

**High-confidence AI (confidence: 0.73)**
```
Text: "Artificial intelligence represents a transformative paradigm shift in
modern society. It is important to note that while the benefits of AI are
numerous, it is equally essential to consider the ethical implications.
Furthermore, stakeholders across various sectors must collaborate to ensure
responsible deployment."

llm_score: 0.80   stylometric_score: 0.62   confidence: 0.73
attribution: likely_ai
```

**Lower-confidence / uncertain (confidence: 0.43)**
```
Text: "I have been thinking a lot about remote work lately. There are genuine
tradeoffs — flexibility and no commute on one side, isolation and blurred
work-life boundaries on the other. Studies show productivity varies widely
by individual and role type."

llm_score: 0.42   stylometric_score: 0.45   confidence: 0.43
attribution: uncertain
```

The 0.30 difference in score (0.73 vs 0.43) produces a meaningfully different label and different attribution, not just a different number.

---

## Transparency Label

All three variants are displayed to readers in plain language. The exact strings:

### High-confidence AI (score ≥ 0.72)

```
⚠️ Likely AI-Generated Content
Our analysis found strong patterns consistent with AI writing across
multiple signals (confidence: 73%). This does not mean the content
has no value — but readers should know it may not reflect the creator's
personal voice. If you are the creator and believe this is incorrect,
you can submit an appeal.
```

### High-confidence Human (score < 0.40)

```
✓ Likely Human-Written
Our analysis found patterns consistent with authentic human writing
(confidence: 68% human). This label is informational —
not a guarantee of authorship.
```

### Uncertain (0.40 ≤ score < 0.72)

```
? Origin Uncertain
Our signals produced mixed results for this content (confidence: 43%).
We cannot confidently classify it as AI-generated or human-written.
If you are the creator, you may submit an appeal to add context.
```

---

## Rate Limiting

**Limits:** `10 per minute; 100 per day` on POST /submit

**Reasoning:**
- A real writer submitting their own work submits at most a few pieces per hour. 10/minute is already generous for legitimate use — a human cannot write and edit faster than that.
- 100/day covers a heavy revision cycle (submit, revise, resubmit) without enabling mass automation.
- An adversary trying to flood the system to map the classifier's decision boundary would be cut off after 10 rapid requests. The 429 response gives no information about the model's internals.

**Observed rate-limit behavior (429 responses after limit exceeded):**

```
200
200
200
200
200
200
429
429
429
429
429
429
```

The first 10 requests in a minute window return 200; subsequent requests return 429 (Too Many Requests) until the window resets.

---

## Audit Log

Every attribution decision and appeal is captured in `audit_log.jsonl` (one JSON object per line). The GET /log endpoint returns the most recent entries.

**Sample log with 5 entries (4 classifications + 1 appeal):**

```json
{"event": "classification", "content_id": "52328c14-...", "creator_id": "test-user-1", "attribution": "likely_ai", "confidence": 0.7262, "llm_score": 0.8, "stylometric_score": 0.6154, "status": "classified", "timestamp": "2026-06-29T04:14:49.740193+00:00"}
{"event": "classification", "content_id": "72f53ab4-...", "creator_id": "test-user-2", "attribution": "likely_human", "confidence": 0.3227, "llm_score": 0.21, "stylometric_score": 0.4917, "status": "classified", "timestamp": "2026-06-29T04:15:10.232592+00:00"}
{"event": "classification", "content_id": "57f04516-...", "creator_id": "test-user-3", "attribution": "likely_ai", "confidence": 0.7488, "llm_score": 0.8, "stylometric_score": 0.6719, "status": "classified", "timestamp": "2026-06-29T04:15:15.293397+00:00"}
{"event": "classification", "content_id": "d6d52533-...", "creator_id": "test-user-4", "attribution": "uncertain", "confidence": 0.4312, "llm_score": 0.42, "stylometric_score": 0.4481, "status": "classified", "timestamp": "2026-06-29T04:15:22.951102+00:00"}
{"event": "appeal", "content_id": "d6d52533-...", "creator_id": "test-user-4", "previous_attribution": "uncertain", "confidence": 0.4312, "status": "under_review", "appeal_reasoning": "I wrote this myself from personal experience working remotely for 3 years. I am a non-native English speaker and my writing style may appear more formal than typical.", "timestamp": "2026-06-29T04:15:29.244451+00:00"}
```

Each entry records: `event`, `content_id`, `creator_id`, `attribution`, `confidence`, both individual signal scores (`llm_score`, `stylometric_score`), `status`, and `timestamp`. Appeal entries additionally record `previous_attribution` and `appeal_reasoning`.

---

## Known Limitations

**Non-native English writers with formal prose structure.** Both signals push toward `likely_ai` for writers whose language-learning background produces uniform sentence lengths and formal vocabulary — even when the work is 100% human-generated. This is the system's most likely source of unfair false positives. The appeal workflow exists specifically for this case, and the confidence threshold is set conservatively (0.72) to reduce but not eliminate these errors.

**Short content (< 50 words / < 3 sentences).** The stylometric signal's variance calculation is unreliable on short samples — one atypically long sentence can dominate. The system returns a result but the label does not include a "short text" caveat. In a production deployment, a minimum length requirement or a caveat in the label would be warranted.

---

## Spec Reflection

**How the spec helped:** Writing the three label variants in plain English in `planning.md` before touching code forced a concrete decision about the 0.72 threshold. If the threshold had been left as "greater than 0.5," the label text would have had nothing specific to say — the act of writing "confidence: 73%" into the label text made the scoring design explicit.

**How implementation diverged:** The planning doc specified a `creator_id` authentication check on the appeal endpoint (only the original creator can appeal). In the implementation, `creator_id` from the appeal request is not compared against the original — it's taken at face value. A real system would require a signed session token. This was a deliberate scope decision: adding auth infrastructure would double the code size without teaching anything new about the classification pipeline.

---

## AI Usage

**Instance 1 — Stylometric scoring logic.** I provided my planning.md's detection signals section and asked the AI to generate `stylometric_score()` with the four metrics I had specified. The AI returned a function using `statistics.variance` from the standard library. I overrode this: the formula requires population variance (dividing by N), not sample variance (dividing by N-1), because we want the actual spread of the sentences we have, not an estimate of the population. I also replaced the raw variance with a normalized form `variance / (variance + 50)` so the metric stays in [0, 1] for all input lengths — the AI's version returned values that could exceed 1 for high-variance texts.

**Instance 2 — Groq prompt design.** I asked the AI to write a classification prompt for the Groq call. It produced a multi-paragraph prompt asking the model to "think step by step." I cut this to a short, direct prompt with explicit output format (`{"ai_score": <float>}`) and a temperature of 0.1. The verbose prompt caused the model to return explanatory text before the JSON, which broke the `json.loads` parse. The minimal prompt with a regex fallback (`re.search(r'\{[^}]+\}', raw)`) is more robust.

---

## Setup & Running

```bash
git clone <repo-url>
cd ai201-project4-provenance-guard
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Create .env with your Groq key:
echo "GROQ_API_KEY=your_key_here" > .env

python app.py
```

**Endpoints:**

```
POST /submit        { "text": "...", "creator_id": "..." }
POST /appeal        { "content_id": "...", "creator_reasoning": "..." }
GET  /log           returns last 50 audit entries
GET  /              health check
```
