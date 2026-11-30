# Keep models independent of the HTTP request

Model code never reads `odoo.http.request` (`request.env`, `request.website`,
...), never imports a controller, and never mixes `request.env` with `self.env`.
Values that come from the request (website, language, host, flags) are resolved
in the controller or `ir.http` and passed down as arguments or context.

`request` does not exist in crons, the shell, RPC calls or tests, and its env may
hold a different context than the recordset's.

# Read the current website from the environment

The current website is `self.env.website`, set from `website_id` in the context.
Do not read `request.website` in models. Outside a website route (backend, ORM
calls, crons), `website_id` is not in the context: fall back explicitly at the
call site, never to "the first website":

```python
website = (self.env.website
           or self.env['website'].browse(self.env.context.get('host_id'))
           or self.env.ref('base.default_website'))
```

# Respect the module dependency graph

A module only uses what the modules in its `depends` define: no `website=True` on
a route declared in `web`, no website snippet selector in `html_builder`, no
mention of `website_sale` in a `website` comment. A lower module offers a generic
hook (a resource, an overridable method) that the upper module fills; an upper
module that needs a lower module's route to behave differently overrides that
route in its own module.

```python
# in website, not in web
class SDummy(WebSDummy):
    @http.route(website=True)
    def s_dummy(self):
        return super().s_dummy()
```

# Think about who can call a route

When adding a route (serving records, for example), decide who may access it and
check what happens when a public (logged-out) user calls it: should it be public,
or restricted to a group? Its access is checked on the server, whatever the UI
shows.
