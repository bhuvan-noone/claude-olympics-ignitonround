# Python Submission — Sample

> **This is a reference repo only. Do NOT submit this repo.**
> **Create your own repository following the same structure shown here, then submit your repo URL.**

This is the reference Python submission for the **Repo Execution Agent**.

---

## Required structure

```
python/
├── agent_config.json     # Required — type, entry, run_command, runtime_version
├── olympics.json         # Required — tool contract (challenge_id, entrypoint, outputs)
├── medal_report.py       # Your repaired tool entry point
├── requirements.txt      # Python dependencies (JFrog only — see below)
├── env_vars.json         # Non-sensitive config (optional)
└── olympic_medals.csv    # Practice dataset
```

---

## `agent_config.json`

```json
{
    "type": "python",
    "runtime_version": "3.11",
    "entry": "medal_report.py",
    "run_command": "python medal_report.py {input}",
    "requirements": "requirements.txt",
    "env_file": "env_vars.json",
    "required_env": [],
    "timeout_seconds": 120
}
```

| Field | Required | Description |
|---|---|---|
| `type` | Yes | Must be `"python"` |
| `runtime_version` | Yes | Python version to use. **Supported: `"3.11"`, `"3.12"`, `"3.13"`** |
| `entry` | Yes | Main script filename (relative to repo root) |
| `run_command` | Yes | Command the agent runs. **Must contain `{input}`** — replaced with the blind CSV path |
| `requirements` | No | Path to `requirements.txt` |
| `env_file` | No | Path to `env_vars.json` |
| `required_env` | No | Env vars your script needs — agent validates before running |
| `timeout_seconds` | No | Max run time in seconds. Default: **120 s** |

---

## `olympics.json`

Declares how the harness runs your tool and where to find the output:

```json
{
    "schema_version": "1.0",
    "challenge_id": "ignition-turnaround-podium",
    "entrypoint": {
        "command": ["python", "{tool_main}", "{input_csv}"],
        "tool_main": "medal_report.py"
    },
    "outputs": {
        "primary": {
            "type": "csv_file",
            "path": "leaderboard.csv",
            "columns": ["country_code", "medals"],
            "fallback": {
                "type": "stdout_csv",
                "row_pattern": "^([A-Za-z]{2,3}),\\s*(\\d+)\\s*$"
            }
        }
    },
    "adapter": "leaderboard_v1"
}
```

`challenge_id` must match exactly — the harness rejects submissions with a wrong value.

---

## Output contract

Your script must produce a leaderboard in one of two ways:

**Option 1 — write `leaderboard.csv`** (recommended):
```
country_code,medals
USA,126
CHN,88
...
```

**Option 2 — print `CODE,COUNT` lines to stdout**:
```
USA,126
CHN,88
```

There is **no `output.json` requirement** for this challenge.

---

## Python packages — JFrog only

**All packages must come from Lilly's JFrog Artifactory.**

The agent sets `PIP_INDEX_URL` automatically — just list packages in `requirements.txt`. **Pin exact versions** to ensure reproducible runs:

```
pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.0
```

Unpinned packages (e.g. `pandas` with no version) are allowed but not recommended — JFrog availability and version resolution can differ from PyPI.

---

## `env_vars.json`

Non-sensitive config committed to the repo. **Never put secrets here.**

```json
{
    "LLM_MODEL": "gpt-4o",
    "OPENAI_MAX_COMPLETION_TOKENS": "4096"
}
```

---

## Testing locally

```bash
# From the python/ folder:
pip install -r requirements.txt
python medal_report.py olympic_medals.csv
cat leaderboard.csv
```

---

## Support

For any questions or confusion, please drop a message in the **"AI&R - Claude Olympics 2026"** Teams channel. The team will get back to you promptly.

