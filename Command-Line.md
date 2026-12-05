# Command Line

```sh
turbodoo [OPTIONS] [PATH]     # the interface, with a folder (or a file, in its folder) open
turbodoo tui [OPTIONS] [PATH] # the same
turbodoo --web [HOST:]PORT [--res COLSxROWS|auto] [OPTIONS] [PATH]   # the same in a web browser
turbodoo addons [PATH] [--json] [--files]
turbodoo models [PATH] [MODEL] [--json] [--depth 1|2] [--incoming]
turbodoo workspace init|show|trust [DIR] [--json]
turbodoo instance info|models|modules NAME [--route ROUTE] [--offset N] [--limit N] [--json]
turbodoo instance fields NAME MODEL
turbodoo about [--json]
turbodoo --version
turbodoo --help
```

The interface's options:

| Option | Meaning |
|---|---|
| `--python PATH` | the interpreter, or its virtual environment |
| `--odoo DIR` | the Odoo Community checkout (holds `odoo/` and `addons/`) |
| `--enterprise DIR` | the Odoo Enterprise addons folder |
| `--addons DIR` | a folder of custom addons (repeat it for more) |
| `--workspace DIR` | the workspace, when it is not the opened folder or above it |
| `--palette NAME` | the colour theme for this run |
| `--colors auto\|truecolor\|256\|16` | the colour depth for this run |
| `--web [HOST:]PORT` | serve the interface to a web browser on this machine (127.0.0.1:8000 by default); see [[Web Mode]] |
| `--res COLSxROWS\|auto` | with `--web`: the screen's size in characters, or `auto` to follow the window |

Exit codes are stable:

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | the command failed (for example, the interface needs an interactive terminal) |
| 2 | usage error |
| 130 | interrupted (Ctrl+C) |
