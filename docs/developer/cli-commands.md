# Commands from the API

[fnas-cli](../user-guide/cli.md) has no list of commands of its own. It reads
the WebUI's OpenAPI schema (`/openapi.json`, over the local socket) and makes
a command of every `/api/` route, the routes of community modules included.
A route added to the WebUI, or a module installed, is a command at once.

The code is `freedomnas-webui/cli/catalogue.py` (commands from the schema),
`cli/run.py` (arguments into a request) and `cli/render.py` (the answer into
text).

## How a route is named

| Part | Comes from | Example |
|------|-----------|---------|
| Section | the first part of the path after `/api/` | `/api/storage/...` → `storage`; a module's `/api/vm/...` → `vm` |
| Name | the route's Python function, `_` → `-`, without the words that repeat the section (singular or plural) | `list_users` under `users` → `users list`; `pool_status` under `storage` → `storage pool-status`; `container_action` under `containers` → `containers action` |
| Arguments in order | the path's `{parameters}`, in the order they appear | `/api/services/{name}/{action}` → `services action NAME ACTION` |
| `key=value` | the query parameters, and the JSON body for every route that takes one | `storage create-dataset parent=tank name=media` |
| Help line | the first paragraph of the function's docstring | |

The function is read back from FastAPI's `operationId`
(`<function><path>_<method>`). When two routes of a section would get the
same short name, both keep their whole function name; give functions names
that say what they do, since that is what an administrator types.

`DELETE` routes ask before running (`--yes` skips the question).

## Hints: `x-fnas-cli`

A route can say more about itself in its OpenAPI operation, under
`x-fnas-cli`. `api/cli_hints.py` has a helper for it:

```python
from api.cli_hints import cli

@router.get("/pools", openapi_extra=cli(
    alias="pool list",
    rows="pools",
    columns=[
        ["name", "name", "words"],
        ["health", "health", "words"],
        ["size", "size", "size"],
    ],
))
async def list_pools(...):
```

| Key | Meaning |
|-----|---------|
| `alias` | One short name, or a list: `"pool list"`, `["user me", "whoami"]`. The longest alias that matches the words typed wins, so `service list` and `service NAME ACTION` can both exist |
| `summary` | The help line, when the docstring does not start with one |
| `hidden` | `true`: not a command. The first-run wizard's and the restore page's routes are hidden (`HIDDEN`) |
| `confirm` | `true`: ask before running, as `DELETE` does (reboot, shutdown, export a pool, import a configuration) |
| `rows` | The key of the answer that holds the list to print as a table |
| `columns` | `[header, key, format]` for each column of that table; `key` may be dotted (`scan.state`) |
| `pairs` | `[label, key, format]` lines printed above the table, or alone when there is no table |
| `tree` | `{"children": [key at depth 0, key below], "label": [keys]}`: each row's nested lists are printed under it, indented, in the `_label` column (`pool status`) |
| `filter` | A key of the rows: the command takes one more argument and keeps only the rows whose value is it, or a dataset or snapshot under it (`dataset list tank`) |

Formats: `size` (bytes, readable), `percent`, `when` (a Unix time), `yesno`,
`flag` (missing reads as *no*), `words` (the default: lists joined, objects as
`key=value`), `addresses` (`ip -j` style `addr_info`, without link-local
addresses).

Without hints, a list of objects is printed as a table of their plain
values (`name`, `id`, `username` first) and anything else as label/value
lines. `--json` always prints the answer as the API gave it.

## In a community module

A module's `api_routes.py` is mounted under its `route_prefix` (`/api/<id>`),
so its routes are already commands under its id. The hints work the same
way; a module that should also run on a WebUI without `api/cli_hints.py`
writes the dictionary itself:

```python
@router.get("/machines", openapi_extra={"x-fnas-cli": {"alias": "vm list", "rows": "machines"}})
async def list_machines(...):
```
