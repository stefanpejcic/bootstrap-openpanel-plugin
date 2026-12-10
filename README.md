# bootstrap-openpanel-plugin

Starter plugin for the OpenPanel user panel (2.0.35+). Fork it, rename the folder, change the pages and actions, and you have your own plugin.

A plugin is a folder of files, not a program: the panel renders its HTML templates inside its own layout and runs the commands listed in `actions.json` with `podman exec` in the user's own containers. Nothing from a plugin ever runs in the panel container or on the server itself.

## Files

```
readme.txt          headers: name, version, menu label, pages
templates/<page>.html   one Go html/template per page, defines "content"
actions.json        commands the pages may run, optional
static/             css, js, images, served at /plugins/<folder>/static/
static/icon.svg     menu icon, drawn in the menu's text colour, optional
```

### readme.txt

```
Plugin Name: Bootstrap Plugin
Plugin URI: https://github.com/you/your-plugin
Author: You
Author URI: https://example.com
Version: 1.0.0
License: MIT
License URI: https://...
Description: One line about what it does.
Menu Label: Bootstrap Plugin
Menu Section: Plugins
Pages: index=Overview, about=About
```

The first page in `Pages` is `/plugins/<folder>`, the others are `/plugins/<folder>/<page>`. With more than one page the panel shows them as tabs. Without `Pages` the plugin has one page, `templates/index.html`.

### Pages

Each `templates/<page>.html` defines `content` (and optionally `alpine_plugins`). It gets everything a built-in page gets, plus:

| | |
|---|---|
| `{{.Plugin.Title}}`, `.Version`, `.Author`, `.Description`, `.Name` | from readme.txt, `.Name` is the folder |
| `{{.Plugin.Static "app.js"}}` | URL of `static/app.js` |
| `{{.Plugin.ActionURL "list_files"}}` | URL to POST to for an action |
| `{{.Page.Label}}`, `{{.Page.Slug}}` | the current page |
| `{{.CurrentUsername}}`, `{{.HostingPlanName}}`, `{{.CSRFToken}}`, `{{.T.Get "text"}}` | the usual layout data |

### actions.json

```json
{
  "list_files": {
    "service": "{php}",
    "command": ["ls", "-la", "/var/www/html/{domain}"],
    "params": { "domain": "[a-z0-9]([a-z0-9.-]{0,251}[a-z0-9])?" },
    "workdir": "",
    "timeout": 15
  }
}
```

- `service` is a service from the user's docker-compose.yml, or `{php}` (default PHP version), `{webserver}` or `{mysql}`.
- `command` is run as is, without a shell. `{param}` and `{username}` are filled in.
- every param needs a regex, the whole value has to match it. Values starting with `-` or longer than 512 characters are refused.
- `timeout` is in seconds, 30 by default, 300 at most.

A page runs an action with a POST to `{{.Plugin.ActionURL "name"}}` and the `X-CSRF-Token` header (the panel sets `csrf_token` in every page). The answer is JSON:

```json
{"ok": true, "exit_code": 0, "output": "...", "json": {...}, "error": ""}
```

`json` is there when the command printed valid JSON. See `static/app.js` for a small helper.

## Installing

From OpenAdmin: **Settings > Modules > Add plugin** lists the plugins from [plugins.yml](https://github.com/stefanpejcic/openpanel-configuration/blob/main/openpanel/plugins/plugins.yml). Install it, turn it on, save, and add it to the feature sets of the plans that should get it.

By hand, on the server:

```bash
git clone https://github.com/you/your-plugin /etc/openpanel/openpanel/plugins/<folder>
# add <folder> to enabled_modules= in /etc/openpanel/openpanel/conf/openpanel.config
# add <folder> to the feature sets in /etc/openpanel/openpanel/features/*.txt
podman restart openpanel
```

To get it listed for everyone, open a pull request that adds it to `openpanel/plugins/plugins.yml` in [openpanel-configuration](https://github.com/stefanpejcic/openpanel-configuration).

## Building with AI

`.claude/skills/openpanel-plugin/SKILL.md` describes the format, the rules and the limits for an AI assistant. Claude Code picks it up when you open this repo.
