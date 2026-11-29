---
name: repo_navigation
description: Bounded workflow for locating Python code with competition-provided graph and semantic search tools.
---

# Repository navigation

1. Extract concrete symbol names, exception types, module paths, and API identifiers from the problem statement and hints.
2. Query `search_similar_code` using a concrete symbol name (`pkg.module.Class.method`, `Class.method`, or `func_name`); run a second distinct symbol query only if the first does not identify plausible targets.
3. Expand 1–3 relevant symbols with `get_code_neighbors`; use `get_code_subgraph` only when multi-hop call or dependency relationships are needed to clarify behavior.
4. Confirm candidates with bounded `read_file` slices (`start_line`, `end_line`, up to 150 lines or 10,000 characters per call), checking callers and existing tests.
5. Stop graph and semantic exploration as soon as source code evidence identifies the likely edit location.

Graph edges and semantic search results may be incomplete; never edit from graph output alone. Keep all work strictly inside `/workspace`, put temporary scratch scripts in `/tmp`, avoid modifying `pytest.ini`, `conftest.py`, or test files to bypass failures, and stay within the remaining tool-call and time budget.