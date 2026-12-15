# Controllers and OWL Components

Two more wizards extend an existing module: **File > Add controller** and **File > Add OWL component** (also in the Explorer's local menu, on a module). Like [[Add Models and Fields]], both show every change as a **diff** before **Apply**, for Odoo 19 and 20; the series is read from the manifest's version, and the dialog's choice counts only when it does not say.

## Add controller

It writes `controllers/<name>.py` with an `http.Controller` and one route, and adds the imports that are missing to `controllers/__init__.py` and to the module's `__init__.py`.

![Add controller](images/add-controller.png)

- **Route**: the path, such as `/library/books` or `/library/book/<int:book_id>`.
- **Type**: `http` answers what the method returns; `jsonrpc` is for JSON-RPC calls.
- **Auth**: `user` (signed in), `public` or `none`.
- **HTTP methods**: `GET, POST`; empty accepts any.
- **Read-only cursor**: `readonly=True`, for a route that writes nothing.

![Its diff](images/add-controller-diff.png)

## Add OWL component

It writes the component's script and QWeb template under `static/src`, and lists them in the manifest's `assets`, in `web.assets_backend` unless you name another bundle. An entry that already loads the files is left as it is.

![Add OWL component](images/add-component.png)

- **Style file**: a `.scss` next to them.
- **Client action**: the component is registered in `registry.category("actions")`, with an `ir.actions.client` record and a menu.
- Odoo 19 components (Owl 2) declare `static props`; Odoo 20 ones (Owl 3) use `useProps`.

![Its diff](images/add-component-diff.png)

After Apply, the new controller or the component's script opens in an editor. The safeguards are those of [[Add Models and Fields]]: a manifest that is not a literal is refused, and only files still as previewed are written.
