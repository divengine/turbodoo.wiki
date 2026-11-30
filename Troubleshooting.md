# Troubleshooting

**Ctrl+Space types a space, or does nothing.** Terminals report Ctrl+Space differently (NUL, CSI u, or xterm's modifyOtherKeys); Turbodoo takes all three. Some terminals, or a desktop's input method, never pass it on: use **Ctrl+N** or **Edit > Complete**.

**"No Python language server".** Install basedpyright where Turbodoo finds it: the `[python]` extra, the interpreter's environment (`pip install basedpyright` there), or the `PATH`. Options > Python and Odoo shows what was found; Options > Restart the Python server starts it again.

**`import odoo` is unresolved.** Give Turbodoo the Community checkout (`--odoo`, or Options > Python and Odoo): the folder that holds `odoo/` and `addons/`.

**The debugger says it needs debugpy.** Install Turbodoo with the `[python]` extra (the release binary carries it). The program you debug needs nothing.

**Alt+letter does nothing.** On macOS, set the terminal's Option key to send Meta (Terminal: Profiles > Keyboard > Use Option as Meta key; iTerm2: Left Option key: Esc+). F10 always opens the menu bar.

**macOS or Windows asks before running the binary.** The binaries are not signed yet. On macOS, allow it in System Settings > Privacy & Security, or install the Python package.

**A shell, docker or ssh route is refused as `not_trusted`.** Those routes run programs named in the workspace's settings: trust the workspace (Instances > Workspace > Trust, or `turbodoo workspace trust`) after reading them.

Anything else: [report an issue](https://github.com/divengine/turbodoo/issues), with `turbodoo about` and what you did.
