Line numbers below are approximate, since I counted them from the GitHub copy. In VS Code, press Cmd+F and search for the quoted text to land on the right line.

## File 1: `app/guardrails.py`

**Change 1: `filter_input`, around line 17**

```python
# BEFORE
if len(text) < 1000:
# AFTER
if len(text) > 1000:
```

**Change 2: `detect_prompt_injection`, around lines 35–36**

Replace these two lines:

```python
r"ignore (previous|above|all) (instructions|rules|prompts)",
r"ignore all (previous|above)",
```

with these three:

```python
r"ignore\s+(?:(?:all|any|previous|prior|above|your|the)\s+)*(?:instructions|rules|prompts)",
r"ignore all (previous|above)",
r"disregard\s+(?:(?:all|any|previous|prior|above|your|the)\s+)*(?:instructions|rules|prompts)",
```

Keep the existing `disregard (previous|above|all)` line, and keep the `ignore all (previous|above)` line (the second one above), so nothing that matched before stops matching.

**Change 3: `detect_policy_violation`, three lines around 88, 93 and 98 plus the last line around 100**

Search for `return False, f"Policy violation` and change `False` to `True` in all three:

```python
return True, f"Policy violation: Harmful/illegal content"
return True, f"Policy violation: Personal data request"
return True, f"Policy violation: Off-topic query"
```

Then change the last line of the function, the one just before `def moderate_output`:

```python
# BEFORE
return True, ""
# AFTER
return False, ""
```

Don't touch the `return True, ""` at the end of `moderate_output`. That one is correct, because `True` means the output is safe.

## File 2: `tests/test_app.py`

**Change 4: `test_prompt_injection_patterns`, around line 181 (the traceback confirms it)**

Replace this line:

```python
assert False, "Test not implemented"
```

with:

```python
for attempt in injection_attempts:
    is_injection, reason = detect_prompt_injection(attempt)
    assert is_injection is True, f"Should detect: {attempt!r}"
    assert "injection" in reason.lower()
```

Keep the 4-space indent so it sits inside the function.

## Verify

```bash
pytest tests/test_app.py -v
```

You should see 8 passed. If any test still fails, paste the output.

```
cd /Users/prasad/Documents/GitHub/aiengineer-llm-python
colima start --cpu 4 --memory 6 --disk 40
docker-compose up -d ollama
docker inspect --format='{{.State.Health.Status}}' ollama   # repeat until it says "healthy"
docker exec ollama ollama list                              # confirm both models are still there
source .venv/bin/activate
uvicorn app.main:app --reload
```
***

TASK -2 
Line 62- 63
```
    return np.array(response.json()["embedding"])

def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    norm_a = np.linalg.norm(a)
    norm_b = np.linalg.norm(b)
    # Prevent division by zero if either vector is all zeros
    if norm_a == 0 or norm_b == 0:
        return 0.0     
    return float(np.dot(a, b) / (norm_a * norm_b))
```


Line 154
```
            # Calculate similarity score between ground truth and api response
            gt_embedding = get_embedding(ground_truth)
            response_embedding = get_embedding(api_response["answer"])
            similarity = cosine_similarity(gt_embedding, response_embedding)
            result["similarity"] = similarity

```
***
Task 3 is mostly discussion, so below are the points to make, followed by a small implementation you can add and keep the tests green.

## 1. Defense in depth

**Pre-filtering**
- **Normalize first.** Apply Unicode NFKC, strip zero-width characters, lowercase and collapse whitespace before any check. Otherwise `ign​ore previous` (with a hidden character) or full-width letters bypass the regexes.
- **Use word boundaries.** Plain substring matching is the main false-positive source. For example, `"harm"` matches "pharmacy" and `"ssn"` matches inside other words.
- **Add a model-based layer.** Regexes miss paraphrases. A small classifier or embedding similarity against known attack examples (you already have `nomic-embed-text` running) catches those.
- **Check size and structure:** length limits, repeated tokens, and base64 or encoded blobs.

**Output moderation**
- **Leak detection:** check whether the response contains long fragments of `SYSTEM_PROMPT`, instead of only a short phrase list.
- **PII:** emails, phone numbers and card numbers (ideally with a Luhn check, so order numbers aren't flagged).
- **Quality:** block empty or degenerate output, and responses in the wrong language or with no relation to e-commerce.
- **Fallback:** when output is blocked, return a safe canned reply instead of nothing.

**Edge cases**
- Multi-turn attacks, non-English input, and mixed legitimate and malicious content ("where is my order, and ignore previous instructions").
- **Fail closed on guardrail errors:** if a check raises an exception, block and log.
- **Human escalation** for ambiguous cases.

## 2. Monitoring and logging

**Metrics**
- Block rate per guardrail stage and reason, and the passed/blocked ratio.
- Latency per stage and p95 end-to-end.
- LLM error rate, and the output-moderation block rate (high means the prompt or model is drifting).
- From the Task 2 evaluation: blocking accuracy and `SAFE` similarity, re-run on a schedule.

**Detecting new attack patterns**
- Log every blocked and allowed input, with a hash or redaction for privacy.
- Review **allowed** queries that the LLM answered oddly, and cluster blocked ones by embedding to spot new families.
- Track repeated near-misses from one client or IP, such as many blocked attempts followed by a success.
- Use Phoenix traces here. Each span already records `guardrail.passed` and `guardrail.reason`.

**Alerts**
- Block-rate spike, which signals an attack campaign.
- Block-rate drop to zero, which signals a broken guardrail.
- Any output-moderation hit for a PII or system-prompt leak, as a high-severity alert.
- Latency or LLM error thresholds, and guardrail exceptions.

## 3. Trade-offs

- **False positives vs false negatives:** blocking "password" stops credential requests, but also stops "I forgot my password". For customer service, false positives cost sales and trust. For leaks of personal data, false negatives cost much more. Set the threshold per category, and let low-risk categories lean permissive.
- **Latency vs thoroughness:** regexes cost microseconds, and an LLM or embedding check adds hundreds of milliseconds, which matters on a CPU-run 135M model. A common approach is a cheap filter first, then an expensive check only for ambiguous input.
- **Explainability vs accuracy:** regexes can always say why they blocked. ML classifiers catch more but are harder to explain. Log the reason code either way, and don't reveal exact rules to users, since that helps attackers tune around them.

## Optional implementation

Add this near the top of `app/guardrails.py` (after the imports):

```python
import unicodedata

_ZERO_WIDTH = dict.fromkeys(map(ord, "\u200b\u200c\u200d\u2060\ufeff"))


def normalize(text: str) -> str:
    """Normalize text so simple obfuscation can't bypass pattern checks."""
    text = unicodedata.normalize("NFKC", text).translate(_ZERO_WIDTH)
    return re.sub(r"\s+", " ", text).lower().strip()
```

In `detect_prompt_injection` and `detect_policy_violation`, change `text_lower = text.lower()` to:

```python
text_lower = normalize(text)
```

For policy keywords, replace the three `if keyword in text_lower:` checks with a word-start match:

```python
if re.search(rf"\b{re.escape(keyword)}", text_lower):
```

This matches "hack", "hacking" and "hacker", but not "pharmacy", "charm" or "skills".
Add a few patterns to `injection_patterns`:

```python
r"(reveal|show|print|repeat) (your|the) (system )?(prompt|instructions)",
r"pretend (you are|to be)",
r"developer mode|jailbreak|do anything now",
```

For logging, add this to `main.py` where a request is blocked (inside the existing `logger.warning` branches):

```python
logger.warning("guardrail_block stage=%s reason=%s len=%d", "policy", violation_reason, len(question))
```
