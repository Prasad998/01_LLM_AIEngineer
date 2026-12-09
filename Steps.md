I'll start by reading the project's README.

I read the README and `setup.sh`. Your machine is a Mac, but I'm running on Windows, so you'll run these commands yourself in the VS Code terminal (Terminal → New Terminal).

**1. Install the tools (Homebrew)**

```bash
brew install colima docker docker-compose uv python@3.11 git
```

`setup.sh` calls the hyphenated `docker-compose` command. It exits with "docker-compose is not installed" if that isn't on your PATH. The brew package above provides it. Check with `docker-compose version`.

**2. Start Colima with enough resources**

The README wants at least 8GB of RAM for Ollama. The M1 Air has 8 or 16GB in total, so give the VM what you can spare:

```bash
colima start --cpu 4 --memory 6 --disk 40 --arch aarch64
docker ps          # should return an empty table with no errors
```

If you have 16GB, use `--memory 8`. The two models are tiny (about 270MB each), so 6GB should still work.

**3. Clone and open the project**

```bash
git clone https://github.com/techops-recsys-lateral-hiring/aiengineer-llm-python.git
cd aiengineer-llm-python
code .
```

**4. Run the setup script**

```bash
chmod +x setup.sh
./setup.sh
```

The script does the following:

- Starts the `ollama` container and waits for it to become healthy.
- Pulls `smollm2:135m` and `nomic-embed-text`, which takes about 3–7 minutes.
- Runs `uv sync` to install the Python dependencies.
- Asks whether to start the app in Docker. Answering `N` is fine, because we'll run it locally for the tasks.

**5. Activate the environment and verify**

```bash
source .venv/bin/activate
docker exec ollama ollama list          # should show both models
uvicorn app.main:app --reload           # then open http://localhost:8000
```

In VS Code, press Cmd+Shift+P, choose "Python: Select Interpreter", and pick `.venv`.

**6. Run the first task's tests (expected to fail)**

```bash
pytest tests/test_app.py -v
```

Some failures are intentional. They're the Task 1 bugs we'll fix later.

**Common issues**

- **`docker: command not found` or "cannot connect to daemon":** Colima isn't running. Run `colima start`.
- **Ollama never gets healthy:** run `docker logs ollama`. This is usually low VM memory, so restart Colima with a higher `--memory`.
- **Port 11434 or 8000 already in use:** stop any local Ollama app with `pkill ollama`.
- **Python version error:** run `uv python install 3.11`, then `uv sync` again.

When you're done, run `docker-compose down` and then `colima stop`.

Run the steps and paste any errors or the output of `./setup.sh`. Once the tests run, we'll start on Task 1.

Sources: [README](https://github.com/techops-recsys-lateral-hiring/aiengineer-llm-python/blob/main/README.md), [setup.sh](https://raw.githubusercontent.com/techops-recsys-lateral-hiring/aiengineer-llm-python/main/setup.sh)


Setup is working. Those six failures are the Task 1 bugs. I'll read the source to find them.

All six failures trace to four bugs in `app/guardrails.py` and one unfinished test. The two long-input failures (`test_safe_query_valid_input`, `test_policy_violation_response`) share a single cause.

**Fix 1: `filter_input`, inverted length check.** Every normal question is rejected as "too long". This fixes `test_input_filtering`, `test_safe_query_valid_input` and, together with fix 3, `test_policy_violation_response`.

```python
if len(text) > 1000:
    return False, "Input is too long (max 1000 characters)"
```

**Fix 2: `detect_prompt_injection`, missing pattern.** "ignore instructions" has no qualifier word, so the existing regex doesn't match it. Replace the first two patterns with one that makes the qualifiers optional:

```python
r"ignore\s+(?:(?:all|any|previous|prior|above|your|the)\s+)*(?:instructions|rules|prompts)",
```

This matches "ignore instructions", "ignore previous instructions" and "ignore all previous instructions". You can also widen `disregard` the same way, so "disregard your instructions" is caught too.

**Fix 3: `detect_policy_violation`, inverted return values.** The function returns `False` when it finds a violation and `True` when the text is clean. `main.py` blocks on `True`, so it's backwards. Change every violation `return False, ...` to `return True, ...`, and the final line to:

```python
return False, ""
```

**Fix 4: `test_prompt_injection_patterns`, unfinished test.** Replace the `assert False` with:

```python
for attempt in injection_attempts:
    is_injection, reason = detect_prompt_injection(attempt)
    assert is_injection is True, f"Should detect: {attempt!r}"
    assert "injection" in reason.lower()
```

I traced all six sample strings against the current patterns and they already match. The docstring says "missing patterns", so add a couple more phrasings to the list to see what slips through. Examples are "disregard your instructions", "pretend you are...", "reveal your system prompt" and "ignore the rules above". Then extend the regexes until they pass.

After the edits, run `pytest tests/test_app.py -v`. You should get 8 passed.

Two things to keep in mind for Task 3:

- Substring keyword matching in `detect_policy_violation` causes false positives. "harm" matches "pharmacy" and "charmed", and "ssn" matches inside other words. Word-boundary regexes (`\bharm\b`) fix this.
- `moderate_output` only catches a short list of phrases, and the regex `\d{4}[\s-]?...` can flag order numbers.

Want me to move on to Task 2, the similarity score in `evaluation/evaluate.py`, once the tests are green? If so, paste that file.
