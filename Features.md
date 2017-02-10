# Feature Overview

## Implemented features

All features currently only work in Ember-CLI apps that use classic structure and are a rough first draft with a lot of room for improvements. Pods and addons are not supported yet.

- Component and helper autocompletion for inline and sub expressions
- Definition providers for (enable features like "Go To Definition" or "Peek Definition"):
  - Components (in Templates)
  - Helpers (in Templates)
  - Models
  - Transforms
- Route autocompletion in `link-to`
- Diagnostics for ember-template-lint (if it is included in a project)

## Planned features

- Addon support ([#32](https://github.com/emberwatch/ember-language-server/issues/32))
- Component and helper autocompletion for block expressions ([#33](https://github.com/emberwatch/ember-language-server/issues/33))
- Definition providers for:
  - Services ([#34](https://github.com/emberwatch/ember-language-server/issues/34))
- Diagnostics for Glimmer parser errors ([#31](https://github.com/emberwatch/ember-language-server/issues/31))
- Autocompletion:
  - Component properties ([#38](https://github.com/emberwatch/ember-language-server/issues/38))
  - Helper arguments ([#39](https://github.com/emberwatch/ember-language-server/issues/39))
  - Service injection ([#35](https://github.com/emberwatch/ember-language-server/issues/35))
  - Models ([#36](https://github.com/emberwatch/ember-language-server/issues/36))
  - Transforms ([#37](https://github.com/emberwatch/ember-language-server/issues/37))
