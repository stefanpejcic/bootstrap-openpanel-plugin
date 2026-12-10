---
name: openpanel-plugin
description: How to build, test and install a plugin for the OpenPanel user panel (folder with readme.txt, templates, actions.json, static). Use when creating or changing an OpenPanel plugin, writing its pages or actions, or explaining how to install or publish one.
---

# OpenPanel plugins

An OpenPanel plugin adds pages to the user panel (the panel hosting customers use, not OpenAdmin). It is a folder of files that the panel reads at startup. It is **not** a program: there is no binary, no server-side code, no hooks into the panel's Go code.

The panel does three things with a plugin:

1. renders `templates/<page>.html` inside its own layout (sidebar, header, theme, translations),
2. serves `static/` files,
3. runs the commands listed in `actions.json` with `podman exec` inside the logged-in user's own containers.

## Hard limits, never work around them

- **Nothing runs on the server or in the panel container.** Actions only run in a service from the user's own docker-compose.yml. There is no way to run a command as root, on the host, in another user's containers or in system containers (openpanel, caddy, mysql of the server). Do not try to add one: no shell scripts, install hooks, cron files, systemd units or binaries. If a feature needs server access, it can't be a plugin.
- **No shell.** `command` is an argv list run directly. `|`, `&&`, `;`, `$()`, redirects and globs are passed as literal arguments. If you need a pipeline, the program in the container has to do it (for example `["php", "-r", "..."]` with fixed code, or a script that already exists in the image). Never build `["sh", "-c", "... {param} ..."]`: a param inside a shell string is a command injection.
- **Params are whitelisted.** Every `{param}` used in `command` or `workdir` must be declared in `params` with a regex. The whole value must match (`^(?:regex)$` is added). Values starting with `-` and values longer than 512 characters are always refused. Keep the regexes tight: domains, numbers, fixed choices like `(on|off)`. Never `.*`.
- Accounts on the root podman context can't run actions at all (they get a 403).
- `timeout` defaults to 30 seconds, max 300. Output over 1 MiB is cut off.
- Plugin folder name: lowercase letters, digits, `-` and `_`, max 64 characters, and never the name of a built-in module (`dns`, `mysql`, `docker`, ...). The folder name is also the module name in `enabled_modules` and in feature sets.
- Page names follow the same rule. `static`, `action` and `icon.svg` are reserved.
- The panel reads plugins at startup. After changing readme.txt or actions.json the panel must restart. Template edits are picked up without a restart.
- A plugin that fails to load (missing template, bad actions.json, bad name) is skipped and the reason is in the panel log (`podman logs openpanel`, look for `plugin <folder> skipped`).

## Layout

```
<folder>/
  readme.txt            required
  templates/index.html  one file per page
  actions.json          optional
  static/               optional, served at /plugins/<folder>/static/<path>
  static/icon.svg       optional menu icon, used as a mask so it takes the menu's text colour
```

## readme.txt

`Key: value` lines in the first 30 lines.

| Header | Use |
|---|---|
| `Plugin Name` | title, default the folder name |
| `Version` | dotted numbers, OpenAdmin compares it with plugins.yml to offer updates |
| `Description`, `Author`, `Author URI`, `Plugin URI`, `License`, `License URI` | shown in OpenAdmin |
| `Menu Label` | sidebar text, default the Plugin Name |
| `Menu Section` | sidebar heading above it, default `Plugins` |
| `Pages` | `slug=Label, slug=Label`. The first is `/plugins/<folder>`, the rest `/plugins/<folder>/<slug>`. Default `index=<Menu Label>` |

Every page listed needs `templates/<slug>.html`.

## Templates

Go `html/template`. A page file defines `content`, optionally `alpine_plugins`:

```html
{{define "content"}}
<div class="p-4 sm:p-6 lg:p-8">
  <h1 class="text-lg font-semibold text-gray-900 dark:text-gray-50">{{.Plugin.Title}}</h1>
</div>
<script src="{{.Plugin.Static "app.js"}}"></script>
{{end}}
```

Data available:

- `.Plugin.Name` (folder), `.Plugin.Title`, `.Plugin.Version`, `.Plugin.Author`, `.Plugin.Description`, `.Plugin.MenuLabel`
- `.Plugin.Static "path"` URL of a static file (with `?v=<version>` for caching), `.Plugin.ActionURL "name"`, `.Plugin.URL "slug"` link to another page of the plugin
- `.Page.Slug`, `.Page.Label`
- layout data: `.CurrentUsername`, `.HostingPlanName`, `.CSRFToken`, `.T.Get "text"` (translation, returns the text if there's none), `.UserAllowed` (map of the user's modules), `.ThemeKit`
- template funcs: `lower`, `upper`, `title`, `contains`, `hasPrefix`, `replace`, `split`, `join`, `trimSpace`, `add`, `sub`, `dict`, `toJSON`

Referencing a field that doesn't exist fails the render with a 500, so stick to the list above.

Styling: the panel's Tailwind build only has the classes the panel itself uses. Common ones (spacing, `text-sm`, `text-gray-*`, `border-gray-200`, `rounded-md`, `bg-white`, `dark:` variants) are safe. For anything else ship `static/style.css` and link it with `{{.Plugin.Static "style.css"}}`. Support dark mode with `dark:` classes. Alpine.js is loaded on every page.

The page has a global `csrf_token` variable. Users may pick another theme (classic or modern), so don't depend on the markup around `content`.

## actions.json

```json
{
  "wp_plugins": {
    "service": "{php}",
    "workdir": "/var/www/html/{domain}",
    "command": ["wp", "plugin", "list", "--format=json"],
    "params": { "domain": "[a-z0-9]([a-z0-9.-]{0,251}[a-z0-9])?" },
    "timeout": 60
  }
}
```

- `service`: a service name from the user's compose file (`php-fpm-8.3`, `redis`, `mariadb`, ...) or an alias: `{php}` = `php-fpm-<DEFAULT_PHP_VERSION>`, `{webserver}` = the service named in `WEB_SERVER` in the user's .env, `{mysql}` = `MYSQL_TYPE` from .env (mysql when unset). The panel refuses services that aren't in the user's compose file. A stopped container makes the command fail with podman's error in `output`.
- placeholders: `{param}` for declared params, `{username}` for the panel username.
- website files are at `/var/www/html/<domain>` in the PHP and web server containers.

Running an action from a page:

```js
const resp = await fetch(url, {
  method: 'POST',
  headers: { 'X-CSRF-Token': csrf_token, 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({ domain: 'example.com' }),
});
const data = await resp.json();
// {ok, exit_code, output, json, error}
```

- 200 with `ok: false` and `exit_code` when the command failed, `output` has stdout and stderr together.
- `json` is set when the command succeeded and printed a JSON object or array.
- 400 a param didn't match, 404 unknown action, 403 root-context account, 409 service not in the user's compose file.
- Every run is written to the user's activity log as `ran plugin <folder> action <name>`.

Only the plugin's own pages call its actions, and only users whose plan has the plugin in its feature set can reach them.

## Installing

OpenAdmin: **Settings > Modules > Add plugin** shows the plugins in `plugins.yml` (https://github.com/stefanpejcic/openpanel-configuration/blob/main/openpanel/plugins/plugins.yml). Install, turn it on, save. Then add the plugin to the feature sets of the plans that should get it (**Hosting plans > Feature manager**). Updates and uninstall are on the plugin's row in Modules.

By hand on the server:

```bash
git clone https://github.com/you/your-plugin /etc/openpanel/openpanel/plugins/<folder>
# add <folder> to enabled_modules= in /etc/openpanel/openpanel/conf/openpanel.config
# add <folder> on its own line to /etc/openpanel/openpanel/features/<set>.txt for each plan
podman restart openpanel
```

The user then sees it in the sidebar under its Menu Section.

## Publishing

Push the plugin to a public git repo with readme.txt at the root. Open a pull request on https://github.com/stefanpejcic/openpanel-configuration adding an entry to `openpanel/plugins/plugins.yml`:

```yaml
  - folder: your-plugin
    name: Your Plugin
    description: One line.
    author: You
    author_uri: https://...
    version: 1.0.0
    license: MIT
    license_uri: https://...
    uri: https://github.com/you/your-plugin
    download: https://github.com/you/your-plugin/archive/refs/tags/v1.0.0.tar.gz
```

`download` must be https, a .tar.gz, .tgz or .zip up to 50 MB, with readme.txt at the root or inside one top folder. Bump `version` in both readme.txt and plugins.yml for an update.

## Checklist before shipping

1. Every page in `Pages` has a template, every template only uses the data listed above.
2. Every `{param}` is declared with the tightest regex that works.
3. No `sh -c`, no command that writes outside the user's own files, nothing that needs root.
4. Actions finish within their timeout on a slow account.
5. The page works in light and dark mode and with the classic and modern themes.
6. readme.txt `Version` matches the plugins.yml entry.
