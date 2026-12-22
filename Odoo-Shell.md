# Odoo Shell

Turbodoo opens Odoo's own interactive shell, `odoo-bin shell`, in a window of the desktop, beside your editors: a Python prompt with `env` on a database, to try a domain, read a record, call a method or fix data while you work on the code.

Turbodoo runs only `odoo-bin shell`, never a shell of the operating system: it is for working with Odoo, not for administering a server.

![Run > Odoo shell: a book created and counted on the library database](images/odoo-shell.png)

## What the shell is

- It runs as Odoo's **superuser**: access rights and record rules do not apply.
- What you do is **undone when the shell ends**, unless you call `env.cr.commit()`. Commit only on a database you mean to change.
- It is Odoo's shell, as on the command line: `env`, `self` (the superuser's user record) and `odoo` are there; `--shell-interface` chooses `ipython`, `ptpython`, `bpython` or `python` among those installed.

## On this machine: Run > Odoo shell

**Run > Odoo shell** asks for the database (Turbodoo never chooses one), an optional configuration file and more arguments (`--shell-interface=python`, `--log-level=warn`...), then shows the whole command and opens only on **Open**:

```sh
python odoo-bin shell [-c FILE] --addons-path=<custom>,<enterprise>,<community>/addons -d DB ...
```

with the interpreter and folders of **Options > Python and Odoo**, as **Run > Odoo server** does (see [[Debugging]]):

- The extra arguments may not carry a password (it belongs in the configuration file or `~/.pgpass`) nor replace the database, the configuration file or the addons path.
- The confirmation shows the database, the configuration file Odoo will read and the database server, found as Odoo finds it, and says that the shell runs as the superuser. A server that is not this computer is shown as **REMOTE**: Enter then cancels, and opening needs the button that names it.
- The shell opens no web port and runs no scheduled actions.

![The confirmation: the database, the server, the command and the warning](images/odoo-shell-confirm.png)

## On an instance: Instances > Odoo shell

**Instances > Odoo shell** opens the shell of a configured instance (see [[Connections and Instances]]) through one of its shell routes, on the instance's database:

| Route | Command |
|---|---|
| `odoo_shell` (this machine) | `[python] odoo-bin shell -d DB [-c FILE]` |
| `docker_exec` | `docker exec -it CONTAINER odoo shell -d DB [-c FILE]`, or `docker compose -f FILE exec SERVICE odoo shell ...` |
| `ssh` | `ssh -o BatchMode=yes -t HOST odoo-bin shell -d DB [-c FILE]` |

The program (`odoo-bin`, `odoo`), the interpreter and the configuration file are the route's settings.

- Only routes you marked for it are offered: tick **Interactive Odoo shell** for the route in **Instances > Manage connections**, or write `"interactive": true` in the route's settings. The JSON-2 API has no shell.
- These routes run programs that the settings name, so they open only in a workspace you trusted, or for your own global instances.
- The confirmation names the instance, the route, the database and the whole command, and warns that the shell is Odoo's superuser. **Cancel is the default** on every route: Tab, then Enter, opens.
- The program gets Turbodoo's environment without the credential variables. ssh uses your agent or key and never asks for a password; docker uses its own permissions.

```json
{
  "name": "staging-docker",
  "kind": "docker_exec",
  "container": "odoo-staging",
  "config": "/etc/odoo/odoo.conf",
  "interactive": true
}
```

## The window

- **Every key goes to the shell**, Turbodoo's shortcuts included (Alt+X, Ctrl+W, F5, the menus): Ctrl+C interrupts the line, Ctrl+D ends the shell, and so on.
- **Ctrl+]** gives the keyboard back to the desktop: then F6, Alt+number, the menus and the other shortcuts work again. A click in the shell, or going back to its window, gives the keyboard to the shell again. The status line says which has it.
- **Shift+PgUp** and **Shift+PgDn** scroll the history; so does the mouse wheel. With **Shift**, the mouse selects, and the selection is copied to the clipboard. Pasting sends the text to the shell.
- When the shell ends, the window stays, saying how it ended, until you close it.
- Closing a window whose shell is still running asks first; so do **Window > Close all** and **Alt+X**, once for all the shells.

## Models and fields at hand

From 0.3.1. Not sure whether the field was `partner_id` or `partner_invoice_id`, or which values a selection takes? Press **Ctrl+]** and then **Ctrl+Space** in the shell's window (or **Edit > Insert model or field...**): a picker of models and fields opens, and what you choose is written at the shell's prompt.

![The picker over an Odoo shell: library.book's tag_ids walked into library.tag, its fields filtered by "name"](images/odoo-shell-assist.png)

- **Type to filter.** Enter on a model lists its fields: type, label, related model, the values of a selection and, from the source, the addon, file and line that declare the field. Odoo's own fields (`id`, `display_name`, `create_uid`...) and those a model takes from its parents (`mail.thread`) are there too.
- **Enter on a relation goes into the related model**, so a path is built a step at a time: `partner_id.country_id.code`. **Enter on a selection** lists its values. **Backspace**, with nothing typed in the filter, goes back one step.
- **What is written**, one button each:

| Button | Writes, for `sale.order` and `partner_id.country_id` |
|---|---|
| **Path** (Enter on a field) | `partner_id.country_id` |
| **Name** | `country_id` |
| **Env model** | `env['sale.order']` |
| **Model name** | `'sale.order'` |
| **Value** (Enter on a value) | the selection's value, quoted: `'draft'` |

- The text lands where the cursor is, **without Enter**: nothing runs until you press it. The keyboard is then the shell's again.
- **Where the models and fields come from:** a shell opened from **Instances > Odoo shell** reads its instance through the instance's JSON-2 route, when it has one: the database's installed modules and fields, as the route's user may see them. The open folder's addons, as their source declares them, are the other source (the **Source** button), and the only one for Run > Odoo shell. Fields are read one model at a time, when you open it, and kept while the window is open. Nothing is typed into your shell to find them.

## In web mode

The shell works the same in [[Web Mode]]: the program runs on the machine that serves Turbodoo, as the language server and the debugger do. The keys the browser keeps for itself (Ctrl+W, Ctrl+N) never reach the shell.

## Availability

The shell needs TurboFrame's console (pyavt, and pywinpty on Windows): it comes with Turbodoo, in the Python package and in the binaries. Where it cannot be installed, the menu items are not shown. The license texts of what the binaries carry are listed by `turbodoo about --licenses`.
