# The Desktop

The Explorer at the left, the editors in the middle, the Outline at the right; menus at the top, the status line at the bottom. Every window has a number (Alt+1..9 goes to it), F5 zooms the active one, F6 and Shift+F6 cycle, Window > Tile and Cascade arrange the editors.

![The desktop](images/desktop.png)

## Explorer

- **Enter** (or a double click) opens a file, or opens and closes a folder. **Right**, Space or a click on `►` unfolds a folder, or a Python file into its symbols: `M` a model with its `_name` or `_inherit`, `F` a field (`author_id: Many2one → res.partner`), `m` a method with its `@api` decorators, `C` a class, `f` a function. Enter on a symbol opens the file at that line.
- Typing filters the tree.
- **Ins** new file, **F7** new folder, **F2** rename, **Del** delete (with confirmation), **Ctrl+X / Ctrl+C / Ctrl+V** cut, copy and paste, **Ctrl+R** refresh, **Alt+F10** or a right click the local menu (also *Move to...*, *Add model to module*, *Add fields to model*, *Add controller*, *Add OWL component*); drag a file onto a folder to move it. Open editors follow a renamed or moved file. Nothing is created, moved or deleted outside the open folder.
- An Odoo addon's folder is marked `♦` with its manifest's version; with the bar on it, the status line sums the addon up: its name, dependencies, files by group and its first problem (see [[Addon Inventory]]).
- In a Git repository, changed files and the folders that hold them are marked, and the bottom border shows the branch (see [[Git]]).

![The Explorer: each addon with its version](images/explorer-addons.png)

![The Explorer's local menu](images/explorer-menu.png)

## Outline

The active file's symbols, redone as you type and following the cursor; Enter or a double click goes to the declaration. Python: models, fields, methods. XML: records, views with what they inherit, actions, menus, templates. JavaScript: OWL components, classes, functions, patches, registry additions. CSS and SCSS: selectors, variables and mixins (see [[Frontend Files]]).

## Dialogs

The file and folder dialogs navigate folders, filter as you type, show each entry's size and date, and remember what was typed (Down opens an input line's history). Esc cancels, Enter presses the default button, Tab goes to the next control, Alt and the highlighted letter goes to that control.

![The file dialog](images/file-dialog.png)

## Themes

Options > Colors previews and chooses among Turbo Pascal, Turbo C, Free Pascal, Modern dark and five Phosphor themes, and the colour depth (automatic, true colour, 256, 16). The choice, the histories and the file marks are kept in `~/.config/turbodoo/preferences.json`; `turbodoo PATH --palette NAME --colors DEPTH` overrides them for one run.

![Options > Colors](images/colors.png)

## Safety

Turbodoo asks before closing or exiting with unsaved changes (Yes saves, No discards, Cancel or C keeps the window), and before overwriting a file another program changed. Save as asks before replacing a file, and refuses a file open in another window. It refuses to open non-UTF-8 or binary files rather than risk rewriting them. Saving replaces the file atomically. Saving a source file never touches an Odoo database.
