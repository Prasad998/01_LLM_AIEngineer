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
