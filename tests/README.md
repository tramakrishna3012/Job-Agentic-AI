# Tests

| File | Covers |
|---|---|
| `test_pipeline.py` | Resume tailoring, rendering and tracking pipeline (LLM and Drive calls stubbed) |
| `test_api.py` | Tracker REST API: bearer-token auth, application listing and stats |

Run from the repository root:

```bash
pip install -r requirements.txt pytest httpx
pytest -q
```
