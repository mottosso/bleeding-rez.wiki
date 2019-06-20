Welcome to the bleeding-rez wiki!

### `alias()` on Windows

- Utilises `doskey`, which works similar to `alias` on Linux
- Does not work with `rez env -- arbitrary command`
- Does not carry across shell, e.g. `start`
- Does not respect cmd.exe scope, e.g. `cmd /Q /K doskey python=c:\python27\python.exe $*` affects parent too

<br>

### Assets

- Single-digit versions, e.g. `v001`
- Representations stored as minor, patch e.g. `v001.fx` for particles, `v001.rbd` for collision mesh, `v001.lod0` for LODs
- Metadata stored in `package.py`, e.g. `label`, `icon`, `comment` and `timestamp`

<br>

### API

```python
from rez import api
api.wheel(install=["six"])
context = api.env("python-3", "alita", "six")
versions = api.search("maya")
latest = next(versions)
api.call("mayapy", context)
```