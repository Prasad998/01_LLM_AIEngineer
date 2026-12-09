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
