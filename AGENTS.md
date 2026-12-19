# Working on bork

The Python entry point is `src/harness.py`. Consult the relevant design notes in `src/specs` before changing the harness. Syntax checks need no model credentials.

Run these checks from the repository root.

```sh
python3 -m compileall -q src *.py
for script in scripts/*.sh; do bash -n "$script" || exit 1; done
python3 -m json.tool .config/bork.json > /dev/null
```
