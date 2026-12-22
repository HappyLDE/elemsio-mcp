# ELEMS Authoring Documentation Index

Use tool schemas directly for simple operations. If ELEMS-specific knowledge is needed, load only the
resources below; do not read all of them by default or reload documents already understood in the
same task.

| Resource | Load when | Do not load merely for |
| --- | --- | --- |
| elements · `elems://docs/elements` | Understanding trees, `mdid`, `domType`, content, attributes, targets, or safe mutation | A tool schema already fully describes a one-field edit |
| styling · `elems://docs/styling` | Editing classes, responsive layout, visual composition, or Tailwind/JIT behavior | Text-only edits |
| pages · `elems://docs/pages` | Creating/editing pages, drafts, previews, publication, structural safety, or deleting/restoring pages | Template-only conceptual questions |
| templates · `elems://docs/templates` | Shared headers/footers, effective templates, template ownership, template publication, or business structured data (JSON-LD) | Page-owned section edits |
| functions · `elems://docs/functions` | Attaching or interpreting `functionType` and `functionData`, or configuring native Events through dedicated tools | Static content/layout work |
| commands · `elems://docs/commands` | Loops, conditions, runtime values, or command parameters | Static pages with no runtime bindings |
| media · `elems://docs/media` | Discovering/uploading/deleting website assets or using media references | No asset work |
| menus · `elems://docs/menus` | Listing or authoring website menu items, including native Page destinations | No menu work |
| localization · `elems://docs/localization` | Adding locales, editing locale-specific values, selectors, routes, fallback, the default language, or the homepage | A known single-locale, nonlocalized change |
| forms · `elems://docs/forms` | Forms, auth/account behavior, links/buttons, embeds, or owned JavaScript | Pure styling |
| content · `elems://docs/content` | Generic collections and `MdPost` records, listings, detail pages, or protected resources | Ordinary page copy |
| ecommerce · `elems://docs/ecommerce` | Products (including hidden draft creation), variants, pricing, carts, checkout, orders, promos, or product bindings | Brochure websites |
| checkout · `elems://docs/checkout` | Cart actions (add-to-cart, quantity, remove), cart pages, the Modern V2 native checkout, and merchant new-order notification status | Product cards without cart actions |
| website creation · `elems://docs/website-creation` | Listing/selecting sites or creating a new account-owned website | Work on an already selected website |
| `elems://docs/markup-v1` | Inserting/importing/replacing structure with canonical Markup V1 | Narrow text/class/behavior writes |

Common routes:

- One icon, text, or class: tool schema; optionally `elements` and `styling`.
- One page-section redesign: `elements`, `styling`, `pages`; add `media` only if assets change.
- Shared header/footer: `elements`, `styling`, `templates`.
- Dynamic locale selector: `elements`, `functions`, `commands`, `localization`, and `templates` when shared.
- New website: `website-creation`, `pages`, `elements`, `styling`; add capability topics only as needed.

Expand documentation scope only when the task expands or a current uncertainty requires it. If the
required capability is absent from tools and these resources, stop and report the limitation.

Website favicon/site-icon identity: read `elems_get_context.favicon`, then use
`elems_set_website_favicon` for existing Media set/replace or null clear. Load
`elems://docs/media` for eligibility, CAS and immediate Website semantics.
