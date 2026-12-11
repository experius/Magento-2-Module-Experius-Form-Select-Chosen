# experius/module-formselectchosen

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

This module has **no** `etc/adminhtml/system.xml`, `etc/config.xml`, or other store configuration. Nothing appears under **Stores → Configuration**. Behavior is controlled only by how you declare UI form fields (see [Features and usage](#features-and-usage)).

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

## Technical reference

The following are **not** present in this module:

| Area | Status |
|------|--------|
| CLI commands | None |
| Cron jobs | No `etc/crontab.xml` |
| Events / observers | No `etc/events.xml` |
| Plugins / preferences | No `etc/di.xml` |
| Database schema / patches | No `db_schema.xml` or `Setup/` |
| Web API | No `etc/webapi.xml` |
| REST / GraphQL endpoints | None |

**Module load order:** `Experius_FormSelectChosen` loads after `Magento_Ui` (`etc/module.xml`).

**Declared setup version:** `1.0.0` in `etc/module.xml` (legacy `setup_version` attribute).

## Uninstall

```bash
bin/magento module:disable Experius_FormSelectChosen
composer remove experius/module-formselectchosen
bin/magento setup:upgrade
```

Remove any `elementTmpl` / `component` references to this module from your custom UI components so Admin forms do not reference missing assets.

## Changelog

Release history is in [CHANGELOG.md](CHANGELOG.md).