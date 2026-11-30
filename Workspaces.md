# Workspaces

A **workspace** is a folder with `.turbodoo/settings.json`, found at or above the folder you open, or named with `turbodoo tui --workspace DIR`. It holds non-secret settings only: its name, its addon folders, its Odoo instances and their access routes, and the setup of Options > Python and Odoo (paths inside the workspace stay relative, so it can be moved and shared).

Your own settings are in `~/.config/turbodoo/settings.json` (`%APPDATA%\turbodoo` on Windows): your private instances and the list of the workspaces you trust.

![Instances > Workspace, before there is one](images/workspace-none.png)

![Instances > Workspace](images/workspace.png)

- **Instances > Workspace** shows it, creates it (**Create workspace**) and trusts it (**Trust...**).
- A malformed file, an unknown key or anything that looks like a secret is reported with the file and the setting, never ignored. Saves are validated first and atomic.
- Preferences go from defaults, to global, to workspace, to the command line. An instance with one name in both files is an error, never a merge.
- **Trust**: a workspace's shell, docker and ssh routes run programs its settings name, so they run only in a workspace you trusted. Trust is decided only in your own settings.

```sh
turbodoo workspace init [DIR]          # create DIR/.turbodoo/settings.json
turbodoo workspace show [DIR] [--json] # its sources and instances, and the global ones
turbodoo workspace trust [DIR]
```

The format and the rules are in the repository's [docs/architecture/targets-and-capabilities.md](https://github.com/divengine/turbodoo/blob/main/docs/architecture/targets-and-capabilities.md), section 3.
