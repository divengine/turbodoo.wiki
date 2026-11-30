# Addon Inventory

`turbodoo addons PATH` (and the Explorer's `♦` marks) lists the Odoo addons under a folder of addons, a repository or one addon, found by their `__manifest__.py`, at most four folders down.

```sh
turbodoo addons ~/src/my-addons            # a table, with the problems found
turbodoo addons ~/src/my-addons --json     # the same as JSON (--files: every file too)
```

- A manifest is read as a literal with `ast.literal_eval` and **never run**: one that is not a literal (a call, a name) is reported, not executed.
- For each addon: its name, version, dependencies, `data`, `demo` and `assets`, `installable`, `application` and `auto_install`, and its files grouped (python, tests, xml, csv, security, static, i18n, other).
- Diagnostics with stable codes: a manifest that is not Python, not a literal or not a dict; a missing `name` or `__init__.py`; a key of the wrong type; a listed file that is not there; an addon inside an addon; an `__openerp__.py`-only folder; a nested Git repository; a folder that cannot be listed; two addons with one name; and dependencies that are not in the folder (an `info`: they may be in another addons path).

It checks structure, not whether Odoo will install the module. No server is needed and nothing is written. The scan is bounded (4 folders deep, 20,000 folders, 5,000 addons), and Odoo Community's 640 addons take about a second.

![The Explorer: each addon with its version](images/explorer-addons.png)
