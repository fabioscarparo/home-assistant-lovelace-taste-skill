# Changelog

## 1.1.0 - 2026-12-01

Added comprehensive HACS default store publishing guidance, review requirements, and security
hardening for Lovelace cards and integrations.

- **HACS default store guide (`references/hacs.md`)**: covers repository and licensing
  requirements, `hacs.json` configuration (omitting deprecated `render_readme`), HACS and
  hassfest validation workflows, absolute README image URLs and My Home Assistant buttons,
  integration brand icons, `hacs/default` submission guidelines, review criteria, and
  post-merge README updates.
- **Attribute escaping and input hardening**: expanded `SKILL.md`, `references/card-api.md`,
  and `references/verification.md` to require escaping interpolated values in HTML attributes
  (icons, entity IDs, option keys, colors) and added a hostile-input scenario and CI validation
  gate to the release checklist.
- **Integration-served cards**: documented moving blocking file and time zone reads off the
  event loop into the executor, registering configuration/file-writing services as admin-only,
  and keeping private files outside `/config/www`.

## 1.0.0 - 2026-11-12

First public release.

- `SKILL.md`: workflow, design system essentials, light and dark, native behavior, entities from
  the device, languages, layout and accessibility, changes to existing cards, shipping.
- `references/design-tokens.md`, `references/card-api.md` and `references/verification.md`.
- Install as a Claude Code plugin, by hand, or as a zip for the Claude apps.
