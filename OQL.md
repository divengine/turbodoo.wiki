# OQL

**OQL** (Object Query Language) asks an Odoo instance small questions in a form close to SQL, and Turbodoo turns each statement into the ORM calls Odoo already offers through its JSON-2 API:

```sql
SELECT name, email, country_id.code FROM res.partner WHERE country_id.code = 'SR' AND email IS NULL;

SELECT user_id, COUNT(*) FROM sale.order WHERE state = 'draft' GROUP BY user_id ORDER BY COUNT(*) DESC;
```

It sends no SQL. It runs as the user of the route's API key, so Odoo applies that user's access rights and record rules to every call, as it does for the web client. It needs an instance with a **JSON-2 route** (Odoo 19 and later): see [[Connections and Instances]]. Shell routes are not used, because they act as the superuser.

![Instances > OQL console: a query's results in a table](images/oql-console.png)

## The language

Keywords are case-insensitive; model and field names are case-sensitive, as in Odoo.

```text
SELECT ( * | item, ... ) FROM model [alias]
  [ JOIN model alias ON parent.field = alias.id ]...
  [ WHERE condition ] [ GROUP BY field, ... ]
  [ ORDER BY field | aggregate [ASC | DESC], ... ] [ LIMIT n ] [ OFFSET n ]

UPDATE model SET field = value, ... WHERE condition [ LIMIT n ]
INSERT INTO model (field, ...) VALUES (value, ...), (value, ...)
DELETE FROM model WHERE condition [ LIMIT n ]
```

- **Items**: a field, a path through many2one fields (`partner_id.country_id.code`), `COUNT(*)`, or `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` of a field, each with an optional `AS name`.
- **Conditions**: `=`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `LIKE`, `ILIKE`, `=LIKE`, `=ILIKE`, `NOT LIKE`, `NOT ILIKE`, `IN`, `NOT IN`, `IS NULL`, `IS NOT NULL`, `CHILD_OF`, `PARENT_OF`, with `AND`, `OR`, `NOT` and parentheses. A bare field means "is set": `WHERE active`.
- **Values**: strings in single quotes, numbers, `TRUE`, `FALSE`, `NULL`, a list in parentheses, or a function.
- **JOIN** is a shorthand for a path: `FROM sale.order o JOIN res.partner p ON o.partner_id = p.id WHERE p.country_id.code = 'SR'` is `WHERE partner_id.country_id.code = 'SR'`. Only joins on a many2one field are accepted.
- **GROUP BY** takes Odoo's date granularities: `create_date:month`, `date_order:week`...
- Several statements are separated by `;`. A comment runs from `--` to the end of the line.

Every name is checked against the model's fields before anything is sent. A wrong name is marked where it is written, with the closest names as suggestions.

### Functions

Turbodoo works out their values before it sends the statement, and shows them in the confirmation of a change:

| Function | Value |
|---|---|
| `today()`, `today(n)` | today's date in the API user's time zone, plus `n` days: `WHERE date_deadline < today(-7)` |
| `now()`, `now(n)` | the current time in UTC, plus `n` hours |
| `uid()` | the id of the API key's user |
| `company()` | the id of that user's current company |

## `.oql` files

Queries you keep are **files** in the workspace, kept in git with the rest of the project. A `.oql` window has:

- SQL's colours;
- the **problems** of each statement underlined once you stop typing: the syntax always, and wrong names once the models' fields have been read (typing never reads anything from the server);
- **completion** with Ctrl+Space: statement keywords at the start, models after `FROM`, `JOIN`, `UPDATE` and `INTO`, and fields along the path you are writing (`country_id.` offers res.country's fields), through aliases.

A file's instance is the one its first line names (it names an instance, never a URL or a credential):

```sql
-- turbodoo: instance=dev
```

Without that line, Turbodoo uses the only instance with a JSON-2 route, or asks once for that window.

![A .oql file: a wrong name underlined, and the fields of res.country offered after country_id.](images/oql-editor.png)

**Run > Run** (Ctrl+F9) in a `.oql` window runs the statement at the cursor, or the statements of the selection in order, and shows the result in the OQL console of its instance. The keyboard stays in the file.

## The OQL console

**Instances > OQL console** opens a window on an instance:

- at the top, an editor with the same colours, problems and completion, and the statements you ran: **Up** and **Down** on an empty editor;
- under it, the number of rows, the time taken and the calls sent, then the target: instance, route, database and user;
- at the bottom, the results. The table loads 200 rows at a time as you scroll. A click on a column's title sorts by it, and typing over the table filters the rows whose text columns hold what you type. Both are done by the server. A many2one shows its name.

**Ctrl+F9** runs the statement at the cursor. The table's cells cannot be edited: a change is always a statement.

The table's menu (**Alt+F10**, or a right click):

| Action | What it does |
|---|---|
| Query *field* | a query on the record that many2one names (`SELECT * FROM res.country WHERE id = 1`), run at once |
| Copy as Python | the same query as code for the Odoo shell: `env['res.partner'].search_read([...], [...])` |
| Send to Odoo shell | writes that code at the prompt of an open [[Odoo Shell]], without running it |
| Copy as CSV | the rows loaded so far, tab-separated, for a spreadsheet |
| Save as .oql | the editor's text into a file of the workspace, with the instance on its first line |
| Calls details | each JSON-2 call that was sent |

## Changing records

`UPDATE`, `INSERT` and `DELETE` are refused unless the route allows changes: tick **Changes** on the JSON-2 route in **Instances > Manage connections** (`"writes": true` in the settings). It is accepted only for your own global instances or in a workspace you trusted. Odoo still decides the rest: the key's user needs the rights to write, create or delete on that model.

Every change is **previewed and confirmed on its own**, even when a file holds several:

- the dialog names the instance, route, database, Odoo version and user; it shows the statement, the functions' values, the domain, how many records change and which (the first 50), and for an `UPDATE` each field's old value beside the new one;
- **Cancel** is the default button: Enter and Esc cancel. Cancelling stops the statements after it;
- a `DELETE` warns that it cannot be undone and asks you to type the number of records. To keep records, archive them instead: `UPDATE ... SET active = FALSE WHERE ...`.

![The confirmation of an UPDATE: the target, the domain and each record's old and new value](images/oql-confirm.png)

The change applies to **the records of the preview**: the condition is not evaluated again, and Odoo writes them all in one transaction or none. Other limits:

- `UPDATE` and `DELETE` need a `WHERE`; to change every record, say so: `WHERE id > 0`;
- at most **1000 records** in one statement: past that, narrow the `WHERE` or add a `LIMIT`;
- `SET` and `VALUES` take plain fields and many2one ids, not one2many or many2many commands.

### The journal and Undo

Before each change Turbodoo writes a journal entry on your machine, never in the workspace: `~/.local/state/turbodoo/oql-journal` (`%LOCALAPPDATA%\turbodoo\oql-journal` on Windows), readable by you only. It holds the target, the time, the statement, the ids and, for an `UPDATE`, the old values. Entries older than 30 days are removed when Turbodoo starts.

**Instances > OQL journal** lists the changes, newest first. **Undo** writes the statements that put a change back into a new window (`UPDATE ... SET <old values> WHERE id IN (...)`, or `DELETE` of the records an `INSERT` created), and never runs them. Read them, then run each one with Ctrl+F9: it goes through its own preview and confirmation. A `DELETE` cannot be undone: its entry keeps the values it read, for reference only.

## Keys

| Key | Where | Action |
|---|---|---|
| Ctrl+F9 | console, `.oql` window | Run > Run: the statement at the cursor, or the selection |
| Ctrl+Space | console, `.oql` window | complete a keyword, model or field |
| Up, Down | the console's empty editor | the statements run before |
| Tab, Shift+Tab | console | from the editor to the table, and back |
| Alt+F10 | the results | the table's menu |
| letters, Backspace, Esc | the results | type, correct or clear the filter |
