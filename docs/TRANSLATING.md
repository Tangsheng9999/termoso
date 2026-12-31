# Translating Termoso

English is the source language and lives in code. Desktop, web and Android keep their strings in Weblate-readable files; adding a language requires a resource file and registration in each app:

| App                   | Source                                             | Translations                        | Format                             |
| --------------------- | -------------------------------------------------- | ----------------------------------- | ---------------------------------- |
| Desktop               | `apps/desktop/src/i18n/en.json` (generated)        | `apps/desktop/src/i18n/<lang>.json` | JSON key-value, key = English text |
| Web cabinet + landing | `web/src/i18n/en.json` (generated)                 | `web/src/i18n/<lang>.json`          | JSON key-value                     |
| Android               | `apps/android/app/src/main/res/values/strings.xml` | `values-<lang>/strings.xml`         | Android resources                  |
| iOS                   | SwiftUI literals and `String(localized:)`          | `Resources/<lang>.lproj/Localizable.strings` | Apple strings (not in Weblate yet) |

## Rules

- Keys are the English sentence as written in code (`tr("Save")`). Placeholders
  are `{name}`; keep every placeholder of the source in the translation.
- Plural entries (used with `trn(count, one, other)`) are keyed by the English
  plural form only (`other`; the singular is just the English fallback) and
  list the forms for the language separated by `|`: Russian uses
  `one|few|many`, English `one|other`, Simplified Chinese uses only `other` (order per language is in
  `src/i18n/index.ts`).
- Do not leave an ordinary UI string identical to the source. Reviewed
  language-neutral entries (brand names, protocols, file names and identifiers)
  are allowed; the desktop tests (`apps/desktop/src/i18n/i18n.test.ts`) check
  these exceptions and missing placeholders.
- Android strings follow the usual `strings.xml` rules; names stay as in
  `values/strings.xml`.

## Workflow

1. `node scripts/i18n-extract.mjs` regenerates `en.json` for the desktop app and
   the web cabinet from the `tr()` / `trx()` / `msg()` calls and the `other`
   form of `trn()`. Strings keyed through variables (`tr(option.label)`,
   labels sent by the server, `` `perm_group:${g}` ``) are kept as long as the
   key still appears as a literal in the TypeScript sources or the Rust crates;
   `ru.json` entries found nowhere are stale (`--stale` lists them, `--prune`
   deletes them). Commit the regenerated `en.json` together with UI changes;
   `--check` (run in CI) fails when it is out of date or `ru.json` has stale
   entries.
2. Translate in `ru.json` / `strings.xml` directly, or through Weblate once the
   project is registered there: `.weblate` in the repository root describes the
   three components (desktop, web, android) for the hosted instance. Weblate
   commits land as pull requests like any other change.
3. Adding a language: create the file, then register it in
   `apps/desktop/src/i18n/index.ts` / `web/src/i18n/index.ts` (the table lookup
   and the language picker) or `values-<lang>/` for Android.

4. Simplified Chinese uses the BCP 47 runtime tag `zh-Hans`. The desktop/web Weblate
   resources use `zh_Hans.json`; Android uses `values-b+zh+Hans/strings.xml`.
   Do not map Traditional Chinese to Simplified Chinese. Keep unlocalized
   messages in English rather than copying them as translated.
5. iOS uses native Apple localization with system/per-app language selection.
   Keep literal SwiftUI labels localizable and use `String(localized:)` for
   known UI strings passed through `String` parameters. Leave server messages,
   hostnames and user-provided text unchanged. Test new locales with Xcode
   and the simulator. An iOS Weblate component is a separate setup task.
