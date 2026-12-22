# Localization

Load this resource for website locales, locale-specific page content, selectors, routes, fallback
behavior, the default language, and which page is the homepage.

## Locale scope

`elems_get_context` reports the website's active locales and `required_markup_locales`.
`elems_add_website_locale` adds or reactivates one ELEMS-supported locale without replacing existing
locales or changing the default. It does not translate page content. Read context again after adding a
locale.

Each localized text value lives in the element's content map. Localized `alt`, `placeholder`, `title`,
and `aria-label` use the canonical locale-specific attribute representation. A text/attribute update
changes only the requested locale and preserves every other locale.

On inspection, `current_value: null` means the requested locale key is missing; `""` means it exists
and is explicitly empty. Pass that exact state as the compare-and-set precondition. Do not copy a
display fallback into `expected_value`.

`locale_resolution` reports whether the requested page locale is native, missing, or publicly served
through fallback. Each target's `locale_value_status` is exact for the requested locale. Fallback
content can explain what a visitor currently sees, but it is never returned as editable content for a
missing locale.

## Default language and homepage (live routing)

Both tools change live routing immediately, not a draft. Like publication, each requires the Entity
owner or admin and an explicit owner request for that change. Neither publishes, unpublishes, or
redirects any page. Requesting the current value returns `not_needed`.

`elems_set_website_default_locale {website_id, locale_code, expected_default_locale_code, dry_run?}`
chooses the locale served at unprefixed URLs (`/` and `/<slug>`). Pass `elems_get_context`'s
`default_locale` as `expected_default_locale_code`; a stale value returns
`default_locale_state_conflict` with the current code. The locale must already be one of the
website's locales and the homepage must be published in it (`default_locale_not_eligible`, reason
`locale_not_configured`, `homepage_missing`, or `homepage_not_published_in_locale`). Always run
`dry_run: true` first: it changes nothing and returns the impact report, with pages lacking a
published translation in the new default, domains that have their own default locale, the URL
effects, and `rollback`. After the change the previous default moves to `/<old>/<slug>`, every
`/<locale>/` URL keeps serving, and canonical URLs, hreflang `x-default`, `base_url`, and locale
selector links follow the new default. Roll back by calling again with the previous code; `rollback`
says whether that call would be accepted.

`elems_set_website_homepage {website_id, page_id, expected_home_page_id}` chooses which existing
same-website page is served at `/` and `/<locale>/`. Pass `elems_get_context`'s
`website.home_page_id` (`null` when unset); a stale value returns `homepage_state_conflict` with the
current id. The page must be an HTML page (not plain text) published in the default locale
(`homepage_page_not_eligible`). The previous homepage stays published at its own slug. Roll back by
calling again with the previous page id.

## Structural and publication behavior

Markup V1 requires non-empty text for every active locale on every text-bearing element and complete
values for each localized attribute used. Read `required_markup_locales`; ELEMS does not invent
translations. Inactive locale keys are rejected.

Draft generation and publication state are locale-aware. Preview can show a draft translation, while
public rendering includes only published locale translations. Publish a page with an explicit locale
and fresh state. Decide whether a requested change applies to one locale or all locales; never assume.

## Canonical locale selector

Inspect `locale_selector_targets[]` and use `elems_configure_locale_selector` with its exact
`target_id`, fresh `selector_hash`, and `preset="website_locales"`. The runtime supplies ordered
active locales, current state, names, icon data, and equivalent-page links. Future active locales then
require no hardcoded selector edit.

Do not hardcode locale arrays, names, or URLs, and do not write raw selector JavaScript or behavior.
A legacy selector is migratable only when all removable behavior is wholly owned by that selector
subtree. Ancestor-scoped, mixed, shared, or unknown behavior must be reported rather than parsed or
rewritten.

The underlying public function/command model uses `functionType="locales"`, a `localeItems` loop, and
bindings such as `localeCode`, `localeName`, `localeUrl`, `localeLang`, `localeHrefLang`,
`localeIconUrl`, and `localeIsCurrent`. Prefer the dedicated selector tool, which preserves styling
and validates the whole subtree.
