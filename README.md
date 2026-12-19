# Adding a Missing Language to JReviews 5.4.x on Joomla 5.x

A practical guide to adding and publishing a language that is not shipped with JReviews, using Ukrainian (`uk-UA`) as a working example.

**Tested with:**

- Joomla 5.4.1
- JReviews 5.4.2 (5.4.x)
- PHP 8.1+

---

## Why simply creating a `Ua` folder does not work

JReviews does not choose its translation folder from the Joomla language tag directly, and it does not use two-letter folder names such as `ua` or `uk`. The legacy translation layer uses **ISO 639-2/3 three-letter language codes** — `eng`, `rus`, `deu`, `ukr`, and so on.

The lookup chain looks like this:

```text
Joomla language tag: uk-UA
        |
        v
cmsFramework::locale()  ->  "uk-UA"
        |
        v
I18n::setLocale()       ->  "uk-ua"
        |
        v
L10n::get("uk-ua")      ->  catalog lookup  ->  "ukr"
        |
        v
components/com_jreviews/jreviews/locale/ukr/LC_MESSAGES/*.po
```

There is an important difference between Russian and Ukrainian in the stock code:

- `ru-RU` is collapsed to `ru` by `cmsFramework::locale()` because the language and region parts are the same (`ru` == `RU`). The catalog already has `'ru'` mapped to `'rus'`, so Russian works.
- `uk-UA` is **not** collapsed, because `uk` != `UA`. The code passes `uk-ua` to `L10n::get()`. The stock catalog contains `'uk'` mapped to `'ukr'`, but it has no `'uk-ua'` entry. The lookup fails, no `.po` file is loaded, and the UI falls back to English.

Creating `Ua`, `ua`, or `uk` without registering the code cannot fix this: the folder must match the value produced by `L10n` (`ukr` for Ukrainian, or the `locale` value you register for a new language).

---

## The translation layers in JReviews 5.4.x

JReviews 5.4.x has two independent translation systems, plus standard Joomla language files for modules and plugins.

| Layer | Location | Folder naming | Used for |
|---|---|---|---|
| Legacy PO/gettext | `components/com_jreviews/jreviews/locale/<code3>/LC_MESSAGES/{default,admin,locale}.po` | Three-letter code from the `L10n` catalog (`eng`, `rus`, `ukr`) | Front-end strings (`__t()`), admin strings (`__a()`), locale/date/number formats (`__l()`) |
| Laravel PHP arrays | `components/com_jreviews/resources/lang/<locale>/{site,cp,cp-access,cp-media,errors,validation}.php` | Lowercased Joomla locale, with `-` replaced by `_`; e.g. `uk` or `uk_ua` | Newer Control Panel pages, front-end components, validation and mail strings |
| Joomla INI files | Module/plugin language folders, Joomla language overrides | Joomla language tag (`uk-UA`) | Module/plugin titles, parameters and standard Joomla strings |

Both JReviews layers fall back to English independently. For complete coverage, translate both.

---

## Step-by-step: adding a missing language

The example below adds Ukrainian (`uk-UA`). The same approach works for any missing language.

### 1. Install the Joomla language pack

Install and publish the target language in Joomla (**System → Manage → Languages**), and make sure the Language Filter plugin is configured for the site. JReviews gets the current language from `Joomla\CMS\Factory::getLanguage()->getTag()`.

If you want a translated JReviews administrator, make sure the administrator/site language is also set to the target language (Joomla can use different front-end and administrator languages).

### 2. Create the legacy locale folder

Choose the three-letter code, create the folder and copy the English PO files as templates:

```bash
cd components/com_jreviews/jreviews/locale

mkdir -p ukr/LC_MESSAGES
cp eng/LC_MESSAGES/admin.po   ukr/LC_MESSAGES/
cp eng/LC_MESSAGES/default.po ukr/LC_MESSAGES/
cp eng/LC_MESSAGES/locale.po  ukr/LC_MESSAGES/
```

The three files are separate domains:

- `default.po` — front-end strings (`__t()`)
- `admin.po` — administrator strings (`__a()`)
- `locale.po` — locale formats such as date formats and decimal separators (`__l()`)

A `LC_MESSAGES.zip` archive inside the locale folder is not read at runtime; JReviews reads the `.po` files directly.

### 3. Translate the PO files

Keep every `msgid` unchanged and translate the `msgstr` values. You can use Poedit, Lokalize, or any text editor.

In the PO header, set the correct language and keep `Plural-Forms` syntactically valid:

```po
"Language: uk_UA\n"
"Plural-Forms: nplurals=2; plural=n != 1;\n"
```

A malformed header line (for example, an extra quote at the end) can make the loader ignore the header or mis-handle plurals. Keep the file in UTF-8.

Untranslated entries can be left as `msgstr ""` — JReviews loads the English PO first and merges the target language over it, so missing translations fall back to English automatically.

### 4. Register the language in `s2framework`

The language catalog lives in:

```text
components/com_s2framework/s2framework/libs/l10n.php
```

#### Case A — the base language already exists, but the regional Joomla tag fails

This is the Ukrainian case: `ukr` => `uk` and `uk` => `locale: ukr` already exist. Only the regional tag `uk-ua` is missing.

Add a base-language fallback in `L10n::__setLanguage()`:

```php
function __setLanguage($language = null) {
    $langKey = null;
    $lookupLanguage = $language;

    if ($language !== null && strpos($language, '-') !== false
        && !isset($this->__l10nMap[$language])
        && !isset($this->__l10nCatalog[$language])) {
        // Regional tags not present in the catalog (e.g. uk-ua) fall back to their base language (uk)
        $lookupLanguage = substr($language, 0, strpos($language, '-'));
    }

    if ($lookupLanguage !== null
        && isset($this->__l10nMap[$lookupLanguage])
        && isset($this->__l10nCatalog[$this->__l10nMap[$lookupLanguage]])) {
        $langKey = $this->__l10nMap[$lookupLanguage];
    } else if ($lookupLanguage !== null && isset($this->__l10nCatalog[$lookupLanguage])) {
        $langKey = $lookupLanguage;
    } else if (defined('DEFAULT_LANGUAGE')) {
        $langKey = DEFAULT_LANGUAGE;
    }
```

This makes `uk-ua` (from `uk-UA`) resolve to `uk` and then to `ukr`.

Also normalize the separator in `I18n::setLocale()` in:

```text
components/com_s2framework/s2framework/libs/I18n.php
```

```php
public function setLocale($locale)
{
    $this->locale = low(str_replace('_', '-', $locale));

    return $this;
}
```

This ensures tags such as `uk_UA` and `uk-UA` are handled the same way.

#### Case B — the language is completely absent from the catalog

For a language that is not represented in `l10n.php` at all (for example Kazakh, `kk-KZ`), add two entries:

```php
// In L10n::$__l10nMap (ISO 639-2/3 code => two-letter code)
/* Kazakh */ 'kaz' => 'kk',

// In L10n::$__l10nCatalog
'kk' => ['language' => 'Kazakh', 'locale' => 'kaz', 'localeFallback' => 'kaz', 'charset' => 'utf-8'],
```

Then name the PO folder `locale/kaz/LC_MESSAGES/`. The regional tag `kk-KZ` becomes `kk-kz`, and the base-language fallback from Case A resolves it to `kk` → `kaz`. Optionally, you can add an explicit `'kk-kz'` catalog entry instead of relying on fallback.

### 5. Translate the newer PHP language arrays

The second translation layer is under:

```text
components/com_jreviews/resources/lang/
```

The stock package only ships `en`. Copy it and translate the values (not the keys):

```bash
cd components/com_jreviews/resources/lang
cp -R en uk
```

For `uk-UA`, the loader checks:

```text
resources/lang/uk_ua/<group>.php
resources/lang/uk/<group>.php        <- fallback without country
resources/lang/en/<group>.php        <- Laravel fallback_locale
```

So a folder named `uk` (lowercase, two letters) covers every Ukrainian regional variant. Do not use the three-letter `ukr` here — that naming is only for the legacy `locale/` PO layer.

### 6. Clear the JReviews cache

JReviews caches translations, language paths and generated JavaScript language files in:

```text
components/com_s2framework/tmp/cache/
```

Delete the contents of `tmp/cache/` (you may keep the `index.html` placeholder files), especially:

- `core/s2_default_<code>` and `core/s2_admin_<code>` — PO translation caches
- `core/locale-<tag>.js` — generated JavaScript language file (for example `locale-uk_UA.js`)
- `core/s2_*_jreviews_paths_*` — cached path/locale registry

Clear the Joomla cache too if caching is enabled. The JavaScript language file is regenerated only when it does not exist, so a stale `locale-uk_UA.js` generated during an earlier failed attempt will keep showing English strings until you delete it.

### 7. Verify

1. Switch the Joomla site language to the target language (`uk-UA`).
2. Open a JReviews front-end page and an administrator JReviews page.
3. Confirm that a new cache file such as `s2_default_ukr` appears in `components/com_s2framework/tmp/cache/core/`.
4. Confirm that `locale-uk_UA.js` contains translated strings instead of English.
5. Temporarily disable Joomla caching if changes do not appear immediately.

---

## Keeping translations across JReviews updates

Editing files inside `components/com_jreviews` and `components/com_s2framework` means a component update can overwrite your translation or the `l10n.php`/`I18n.php` patches.

JReviews supports overrides in the template:

### Legacy PO overrides

```text
templates/jreviews_overrides/locale/<code3>/LC_MESSAGES/default.po
templates/jreviews_overrides/locale/<code3>/LC_MESSAGES/admin.po
templates/jreviews_overrides/locale/<code3>/LC_MESSAGES/locale.po
```

Override PO files are loaded after the core language files and merged over them. You only need to include the strings you want to override, not full copies. The folder name is still the three-letter code (`ukr`).

### Laravel PHP overrides

```text
templates/jreviews_overrides/resources/lang/<locale>/<group>.php
```

For example: `templates/jreviews_overrides/resources/lang/uk/site.php`. Only the changed keys need to be present; arrays are merged recursively.

The catalog patch in `l10n.php` (and the `I18n.php` normalization) still has to be reapplied after a component update if the language is missing from the stock catalog. Keep those changes as a `.patch` file in your language repository so they are easy to reapply.

---

## Publishing your language pack on GitHub

A clean repository structure for a shareable language pack:

```text
jreviews-language-ukr/
├── README.md
├── locale/
│   └── ukr/
│       └── LC_MESSAGES/
│           ├── admin.po
│           ├── default.po
│           └── locale.po
├── resources/
│   └── lang/
│       └── uk/
│           ├── site.php
│           ├── cp.php
│           ├── cp-access.php
│           ├── cp-media.php
│           ├── errors.php
│           └── validation.php
└── patches/
    ├── l10n-regional-fallback.patch
    └── i18n-setlocale-normalize.patch
```

Include in the repository README:

- Joomla, JReviews and PHP versions tested
- The Joomla language tag (`uk-UA`) and the internal JReviews locale code (`ukr`)
- Installation instructions (which folders to copy or which archive to extract)
- A note that core patches must be reapplied after JReviews updates, or how to move translations into `templates/jreviews_overrides`
- Whether any strings are still untranslated or fall back to English
- License and attribution for the original translation files

Create and publish the repository with the GitHub CLI:

```bash
cd jreviews-language-ukr
git init
git add .
git commit -m "Add Ukrainian (uk-UA) language pack for JReviews 5.4.x"

gh repo create <your-account>/jreviews-language-ukr \
  --public \
  --description "Ukrainian (uk-UA) language pack for JReviews 5.4.x on Joomla 5.x" \
  --source=. \
  --push
```

If you prefer not to edit core files, publish the PO/PHP files as a template override pack and include the small `l10n.php` patch separately. If you do publish a core patch, name it clearly and state the JReviews version it was tested against, because `l10n.php` and `I18n.php` can change between releases.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Whole component switches to English on `uk-UA` | `uk-ua` does not resolve to `ukr` in `L10n` | Apply the regional fallback or add an explicit `uk-ua` catalog entry |
| Folder `Ua`, `ua`, or `uk` in `locale/` is ignored | Legacy layer uses three-letter catalog code | Use `locale/ukr` (or the `locale` value registered for that language) |
| Some newer Control Panel strings stay English | `resources/lang/<locale>` missing | Copy `resources/lang/en` to `resources/lang/uk` and translate it |
| Translations worked, then reverted after update | Component update overwrote language files or patches | Put translations in `templates/jreviews_overrides` and reapply the `l10n.php` patch |
| PO edits do not appear | Stale cache | Delete contents of `components/com_s2framework/tmp/cache/` |
| Front-end is Ukrainian, administrator is English | Different Joomla languages for site and admin | Set administrator/user language to `uk-UA` |
| Plural strings or headers behave oddly | Invalid PO header (`Plural-Forms`, stray quote) | Validate the PO file and fix the header |

---

## Summary

To add a missing language to JReviews 5.4.x:

1. Install the Joomla language pack.
2. Create `jreviews/locale/<code3>/LC_MESSAGES/` using the three-letter code from the `L10n` catalog.
3. Make the Joomla tag resolve to that code — add a base-language fallback or catalog entries in `l10n.php`, and normalize `setLocale()`.
4. Translate `default.po`, `admin.po` and `locale.po`.
5. Optionally add `resources/lang/<locale>/` PHP arrays for the newer translation layer.
6. Clear `components/com_s2framework/tmp/cache/`.
7. Move custom translations into `templates/jreviews_overrides` to survive updates, and publish the pack on GitHub so others can reuse it.
