# Turbodoo

**An IDE for Odoo development, in the terminal.**

Turbodoo is a keyboard-first development environment for Odoo addons: open a folder of addons, edit Python, XML, JavaScript and SCSS, complete and navigate Python through a language server that reads your Odoo source, debug scripts and a local Odoo server, generate and extend modules with a preview of every change, and explore the models of a whole Odoo tree, without leaving the terminal.

It is built in the spirit of the Borland IDEs: a desktop of overlapping windows, drop-down menus, dialogs with shadows, and a status line that always tells you the next key. It works over SSH, inside tmux, on the server where the addons live.

![Turbodoo in under a minute: the Explorer marks each addon, a Python file unfolds into its models and fields, the editor and the Outline, then Window > Odoo models](images/tour.gif)

## What you can do today

- **Edit an addon.** Python, XML, HTML, JavaScript, CSS and SCSS with their colours, QWeb directives marked, an Outline of models, fields, methods, XML records, views, templates, OWL components and stylesheet selectors: see [[The Desktop]] and [[Editing]].
- **Python intelligence that knows Odoo.** Completion, signatures, go to definition into Odoo Community and Enterprise, references, hover and diagnostics, through basedpyright, with the Odoo source you configure: see [[Python Intelligence]].
- **Debug.** Breakpoints, steps, the call stack and variables, for a Python script or a local Odoo server on a database you name: see [[Debugging]].
- **Odoo shell.** Odoo's own `odoo-bin shell` in a window beside the editors, on a database you name or on an instance through its shell route: see [[Odoo Shell]].
- **Query an instance.** OQL, close to SQL, over an instance's models through its JSON-2 API and the API user's rights: `.oql` files with completion of models and fields, and the OQL console with a table of results. Changes are previewed and confirmed one by one, on routes you allowed: see [[OQL]].
- **Generate and extend modules.** File > New Odoo module writes an Odoo 19 or 20 module after a preview of every file; Add model and Add fields change an existing module only after showing the diff: see [[New Odoo Module]] and [[Add Models and Fields]]. Add controller and Add OWL component work the same way: see [[Controllers and OWL Components]].
- **Understand the code base.** The addon inventory reads every manifest without running it; Window > Odoo models shows each model's fields, extensions and relations across the addons, alone or compared with a running instance: see [[Addon Inventory]] and [[Odoo Models]].
- **Frontend files.** F12 from an `inherit_id`, `ref`, `t-call` or a component's template to its declaration, and from a manifest's assets to the files: see [[Frontend Files]].
- **Git.** Changes, diffs, commits and history: see [[Git]].
- **In a web browser.** `turbodoo --web` serves the same desktop to a browser on this machine, each tab its own Turbodoo: see [[Web Mode]].
- **Workspaces and instances.** Non-secret settings in `.turbodoo/settings.json`, named Odoo instances with their routes (the JSON-2 API, an `odoo-bin shell`, docker, ssh), secrets kept out of files, and read-only inspection of a running Odoo: see [[Workspaces]] and [[Connections and Instances]].

Turbodoo is free software under the GPL, version 3 or later. It is at an early stage: what is here is tested, in CI, on every change (see [[Testing and Quality]]); what is planned is said to be planned.
