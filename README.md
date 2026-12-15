> :warning: cwrap is no longer used in https://github.com/equinor/resdata and is therefore deprecated and is no longer maintained. 

# cwrap

cwrap is a Python wrapper around C code, building upon ctypes.

# Examples

See `examples/`

# Installing
```
pip install cwrap
```

# Running tests

```bash
git clone https://github.com/equinor/cwrap
cd cwrap
uv sync --all-groups
uv run pytest -sv tests
```
