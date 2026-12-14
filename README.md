![Form Select Chosen](docs/images/banner.svg)

# experius/module-formselectchosen

## Business value / Commercial overview

### Problem and audience

Magento Admin forms often use native HTML `<select>` and multiselect fields. When an integrator defines dozens or hundreds of options (categories, attributes, related entities, multi-value settings), those controls are slow to scan and awkward to use—especially multiselects.

**Experius_FormSelectChosen** is a small developer toolkit: it makes Admin **select** and **multiselect** fields easier to work with by rendering them with [jQuery Chosen](https://harvesthq.github.io/chosen/) (searchable dropdown, clearer multiselect chips). It does not change catalog, checkout, or customer-facing pages by itself.

| Audience | How they are affected |
|----------|------------------------|
| **Developers / agencies** | Install the package and point custom Admin UI form fields at this module’s components and templates. |
| **Admin users** (merchants, content editors, operations staff) | See improved dropdowns only on Admin screens where a developer has wired these components—there is no global “turn Chosen on” setting. |
| **B2C / B2B shop owners** | Benefit indirectly: faster, less error-prone configuration in the back office when their forms use long option lists. |
| **Customers (storefront)** | **Not affected.** Nothing in this package ships to the storefront. |

### Key benefits

- **Search within long option lists** in Admin (Chosen behavior, via bundled library v1.6.2).
- **Clearer multiselect UX** than a plain HTML multiselect on supported fields.
- **Familiar Magento UI integration**: components extend core `Magento_Ui` select / multiselect elements; optgroups and standard Knockout bindings continue to work as in core.
- **Self-contained**: Chosen is bundled under `view/adminhtml/web/js/`; RequireJS maps `jquery/chosen` for Admin.

### Example scenarios (when a developer uses this module)

1. **Custom module system configuration** — A long list of websites, stores, or custom entities in a `ui_component` form field is switched to Chosen so admins can type to filter options.
2. **Operational Admin grids / forms** — Internal tools built with UI components (order metadata, CMS-related pickers, integration mappings) use multiselect Chosen for many simultaneous selections.
3. **Extension-to-extension consistency** — Multiple Happy Horizon / Experius Admin modules can reuse the same `elementTmpl` / `component` pair instead of each bundling Chosen separately (this package is widely installed across client sites).

### Where it is visible

| Surface | Visible? |
|---------|----------|
| **Storefront** (Luma, Hyvä, or other) | No — no `view/frontend` assets in this repository. |
| **Magento Admin** | Yes — only on forms whose field XML references this module’s templates and JS components. |
| **CLI** | No dedicated commands; standard `bin/magento module:*` and `setup:*` apply at install time only. |

### Related dependencies (merchant-facing)

- **Required Magento module:** `Magento_Ui` (declared in `etc/module.xml`). Standard on Magento 2 Admin.
- **Other Experius modules:** None declared in `composer.json` or `module.xml`. No hard dependency on other Experius packages.
- **Composer package name for procurement:** `experius/module-formselectchosen`.

### Limitations — what this module does **not** do

- Does **not** add **Stores → Configuration** settings or feature flags.
- Does **not** automatically upgrade every Admin dropdown; each field must be configured in XML (or equivalent UI component definition).
- Does **not** affect checkout, customer account, or catalog pages on the storefront.
- Does **not** provide REST/GraphQL APIs, cron jobs, or database tables.
- Does **not** ship Hyvä or Luma theme templates; storefront theme choice is irrelevant to this package.
- Uses a **legacy jQuery plugin** (Chosen 1.6.2); customization beyond the provided templates requires developer work (custom `elementTmpl`, Chosen options object).

---

## Description

Magento 2 module **Experius_FormSelectChosen** adds [jQuery Chosen](https://harvesthq.github.io/chosen/) (v1.6.2, bundled) to **Magento Admin** UI form fields. Use it when a standard `select` or `multiselect` is hard to use because the option list is long: Chosen provides search, improved styling, and a better multiselect experience.

The module does not add store configuration or frontend behavior. It only supplies Admin UI Knockout components, templates, styles, and a RequireJS alias for the Chosen library.

## Requirements

| Requirement | Source |
|-------------|--------|
| Magento module `Magento_Ui` | `etc/module.xml` (`<sequence>`) |
| PHP / Magento core versions | Not declared in `composer.json` (`require` is empty) |

Ensure your project already satisfies Magento 2’s base requirements for UI components in the Admin area.

## Installation

```bash
composer require experius/module-formselectchosen
bin/magento module:enable Experius_FormSelectChosen
bin/magento setup:upgrade
bin/magento setup:static-content:deploy
```

If static content deployment is already part of your deploy pipeline, run it for the Admin locale(s) you use.

## Configuration

### Store configuration (`system.xml` / `config.xml`)

This module defines **no** configuration paths. The repository contains:

- **No** `etc/config.xml`
- **No** `etc/adminhtml/system.xml`
- **No** `etc/adminhtml/config.xml`

Nothing appears under **Stores → Configuration**. Defaults, website scope, and store view scope do not apply—behavior is entirely field-level in UI component XML.

### ACL (`acl.xml`)

**No** `etc/acl.xml`. The module does not register Admin menu items or ACL resources. Access is governed by whatever Admin ACL already protects the form being edited.

## Features and usage

### RequireJS

`view/adminhtml/requirejs-config.js` maps the Chosen library:

- `jquery/chosen` → `Experius_FormSelectChosen/js/chosen.jquery.min`

### Single select (Chosen)

In your Admin UI form field configuration (for example in a `ui_component` XML `form` field `argument` / `item` structure), set:

```xml
<item name="elementTmpl" xsi:type="string">Experius_FormSelectChosen/selectChosen</item>
<item name="component" xsi:type="string">Experius_FormSelectChosen/js/component/select.chosen</item>
```

The template `selectChosen.html` applies the Knockout `chosen` binding with `width: '100%'`.

### Multiselect (Chosen)

```xml
<item name="elementTmpl" xsi:type="string">Experius_FormSelectChosen/multiselectChosen</item>
<item name="component" xsi:type="string">Experius_FormSelectChosen/js/component/multiselect.chosen</item>
```

The template `multiselectChosen.html` also uses `chosen: { width: '100%' }`.

### Chosen options

`select.chosen.js` and `multiselect.chosen.js` extend `Magento_Ui/js/form/element/select` and `Magento_Ui/js/form/element/multiselect` respectively. They register a Knockout binding handler `chosen` that passes an options object to jQuery Chosen and refreshes the widget when `options` or `selectedOptions` observables change.

To customize Chosen behavior (placeholder, `disable_search`, etc.), use your own `elementTmpl` and pass a different object to the `chosen` binding. See the [Chosen documentation](https://harvesthq.github.io/chosen/) for supported options.

### Scope

Assets live under `view/adminhtml/` (Admin only). There is no `view/frontend` in this package.

## Complete technical reference

Inventory below reflects **all files in this repository** (verified by module tree). Items marked “none” mean the corresponding `etc/` or code path is absent—not that Magento core lacks the concept elsewhere.

### Module identity

| Item | Value |
|------|--------|
| Composer package | `experius/module-formselectchosen` |
| Magento module name | `Experius_FormSelectChosen` |
| Registration | `registration.php` |
| Load sequence | After `Magento_Ui` (`etc/module.xml`) |
| Legacy `setup_version` | `1.0.0` (`etc/module.xml`) |
| License (composer) | OSL-3.0, AFL-3.0 |

### `etc/` configuration and wiring

| File | Present |
|------|---------|
| `etc/module.xml` | Yes |
| `etc/di.xml` (plugins, preferences, virtual types) | No |
| `etc/events.xml` (observers) | No |
| `etc/crontab.xml` | No |
| `etc/webapi.xml` / `etc/webapi_rest.xml` | No |
| `etc/config.xml` | No |
| `etc/adminhtml/system.xml` | No |
| `etc/adminhtml/routes.xml` / controllers | No |
| `etc/acl.xml` | No |
| `etc/db_schema.xml` / `etc/db_schema_whitelist.json` | No |
| `Setup/` patches or install scripts | No |

### Configuration paths (XML paths)

**None.** No `config.xml` or `system.xml` entries exist in this module.

### Admin screens, menus, and UI components

| Item | Present |
|------|---------|
| Dedicated Admin menu / page | No |
| `view/adminhtml/layout/*.xml` layout handles | No |
| `view/adminhtml/ui_component/*.xml` grids or forms owned by this module | No |

This module only provides **reusable** Admin form building blocks. Screens appear when **other** modules (or project code) reference:

- `Experius_FormSelectChosen/selectChosen` / `multiselectChosen` (`elementTmpl`)
- `Experius_FormSelectChosen/js/component/select.chosen` / `multiselect.chosen` (`component`)

### Storefront (frontend)

| Item | Present |
|------|---------|
| `view/frontend/` | No |
| Layout XML handles | None in this package |
| Frontend templates / JS | None |
| **Hyvä vs Luma** | Not applicable on the storefront—no frontend assets. Admin uses Magento’s standard Admin UI (not Hyvä Admin unless your project replaces Admin globally; this module does not encode Hyvä-specific code). |

### Adminhtml assets (complete file list)

| Path | Role |
|------|------|
| `view/adminhtml/requirejs-config.js` | Maps `jquery/chosen` to bundled Chosen |
| `view/adminhtml/web/js/chosen.jquery.min.js` | jQuery Chosen 1.6.2 (AMD wrapper) |
| `view/adminhtml/web/js/component/select.chosen.js` | UI component extending core select + `chosen` KO binding |
| `view/adminhtml/web/js/component/multiselect.chosen.js` | UI component extending core multiselect + `chosen` KO binding |
| `view/adminhtml/web/template/selectChosen.html` | Single-select template, `chosen: { width: '100%' }` |
| `view/adminhtml/web/template/multiselectChosen.html` | Multiselect template, `chosen: { width: '100%' }`, default `size` 6 |
| `view/adminhtml/web/css/source/_module.less` | Chosen widget styles (Harvest/MIT; admin styling hooks) |

### Plugins, preferences, and observers

| Mechanism | Present |
|-----------|---------|
| Plugins (`<type>` / `<plugin>` in `di.xml`) | No |
| Preferences (`<preference>`) | No |
| Event observers | No |

Behavior is implemented only in the two JS UI components (subclassing core elements + Knockout binding).

### CLI commands

**None.** No `Console/` command classes and no `di.xml` command registration.

### Cron jobs

**None.** No `etc/crontab.xml`.

### Database

**None.** No tables, columns, or schema patches in this repository.

### Web API

**None.** No `webapi.xml`, no service contracts under `Api/`, no REST or GraphQL exposure from this module.

### Translations (`i18n/`)

**None.** No `i18n/en_US.csv` or other locale files in this package. Admin copy comes from Chosen and from the parent form’s labels (defined elsewhere).

### PHP application code

**None** beyond `registration.php`. No `Controller`, `Model`, `Plugin`, `Observer`, or `Block` PHP classes in this repository.

### Compatibility notes

| Topic | Determination from code |
|-------|-------------------------|
| **PHP version** | Not constrained in `composer.json` (`require: {}`). Follow your Magento core’s PHP requirement. |
| **Magento version** | Not constrained in `composer.json`. Requires `Magento_Ui` (standard Admin UI stack). |
| **Hyvä storefront** | No impact; no frontend delivery. |
| **Luma / blank storefront** | No impact; no frontend delivery. |
| **jQuery / RequireJS Admin** | Yes—components depend on `jquery`, `ko`, and `Magento_Ui` form elements. |

## Uninstall

```bash
bin/magento module:disable Experius_FormSelectChosen
composer remove experius/module-formselectchosen
bin/magento setup:upgrade
```

Remove any `elementTmpl` / `component` references to this module from your custom UI components so Admin forms do not reference missing assets.

## Changelog

Release history is in [CHANGELOG.md](CHANGELOG.md).