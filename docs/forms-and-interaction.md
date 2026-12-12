# Forms and Interaction

Load this resource for forms, links/buttons, auth/account behavior, passive embeds, or existing owned
JavaScript.

## Links, buttons, and forms

Use semantic `a` for navigation and `button` for actions. Link mutation is limited to inspected
`attribute:href` targets and safe relative or external URLs. Do not simulate a link with raw script.
Keep labels accessible and preserve focus states. Images and icon-only controls need meaningful alt or
`aria-label` text as appropriate.

Generic forms use `functionType="form"`, an allowlisted `formType`, and canonical descendant input
bindings. A provider alone does not create a working form: contact submissions require a semantic
`<form>` root with `method="POST"` and a real submit control. A form action is runtime behavior, not
arbitrary endpoint configuration.
A guest form inside an existing cart provider may use the cart-backed native form contract without
its own `functionType="form"`. Descendant `formInput` bindings must use `name:<field>|prop:value`
with a matching `name="input_<field>"` on an input, select, or textarea. `formItemIsChecked` must
bind a matching checkbox or radio. Nested forms, HTML `action` endpoints, password bindings, and
commands outside the shared Runtime allowlist are rejected.

For a native contact form on a normal Page, read `elems://docs/markup-v1`, then call
`elems_validate_markup` and `elems_import_markup` with `behavior_profile="contact_form"`, passing the
same validated Markup V1 string and profile to both. The bounded profile accepts one semantic form
with `fn="form"`, `fnData.formType="contact"`, an optional custom recipient expressed by
`fnData.contactEmailCustom="true"` and a valid `fnData.contactEmail`, and any number of well-formed
fields. Each bound control uses `name="input_<field>"` and
`cmd.formInput="name:<field>|prop:value"`. Include a hidden
`input_elemss="square"` challenge control required by the existing Runtime contact path, an explicit
`button type="submit"` or `input type="submit"`, and `if:formSuccess` and `if:formError` state
elements. Native HTML `required` on `input`, `select`, or `textarea` represents required state; omit
it for optional fields. For example, name/email/message can be required while company/phone remain
optional. Provider configuration alone is not sufficient: the Runtime submission branch needs the
semantic form and challenge control before it can send the message.

The profile rejects nested forms, `action`, methods other than POST, external endpoints, unsupported
behavior, and raw HTML. Use `contact_form` on both validation and import; the default profile remains
static-only. Inspection returns `behavior_targets[].contact_form` with the semantic tag, POST method,
provider type, recipient, each field's native control type, binding and required flag, challenge,
explicit submit type, and success/error bindings. Element attributes and behavior commands remain
available in the same inspection for exact readback.

Other generic forms use their existing documented runtime contracts. Validate required fields,
error/success states, keyboard behavior, and empty/submission states in the draft preview.

## Native Event session controls in inactive mode

MCP 1.60.0 adds a dedicated workflow; generic command and dynamic-context guards remain unchanged.

1. Inspect `elems_get_event_session_bindings` with an owned Website, Page, Event and existing `form_id`.
   A neutral registration-card `div` is a supported inactive prototype. Use `session_bindings.root_id`
   and its whole-source `revision`. Readback includes explicit bindings, localized canonical sessions,
   the `eventid` owner field and disabled submit state. Existing native `eventMirror` / `subitems` /
   `item access:id|prop:name` templates are described read-only with their Event sessions.
2. Supply the complete `controls` list with `mode: inactive`, Page/root/revision/Event/form IDs.
   Each control names one existing `session_id`, `checked: true | false` and `labels` for every own
   Page locale. Labels may include the canonical session time and title. IDs are never invented.
   `operation: associate` takes existing `checkbox_id` and `label_id`: a native checkbox in a
   wrapping label and a plain label-text leaf. Non-empty input names cannot be reassigned.
   `operation: create` takes existing `parent_id`, sequential insertion `position`, and optional
   `row_classes`, `input_classes`, `label_classes`; it creates only a wrapping label, native input and
   text span. Ordinary scoped structure tools can create date headings or remove an attendance field.
3. Call `elems_validate_event_session_bindings`, then pass the exact validated proposal to
   `elems_configure_event_session_bindings`. Every save rechecks scope, identity and revision. Include
   all existing bindings; omission, reassignment and duplicate control/session identities are rejected.
   If a coming-soon prototype has no native disabled attribute, explicitly supply
   `disable_submit_ids` with inspected `submit_controls[].element_id` values. Preparation may disable
   only those controls, never enable them. All submit controls must be disabled in the validated result.
4. Read back `session_bindings`, Event/generated configuration and locale publication state. Saves
   regenerate the existing generated configuration and active-locale drafts, never publish. `source_saved: true`
   with `draft_status: regeneration_required` requires readback and ordinary draft regeneration; never
   replay a stale creation. Publication requires a separate authorized call.

Canonical binding uses ordinary `MdElement` page elements: checkbox `type=checkbox`, `name=<existing eventItem
ID>`, `value=on`, optional `checked`, a wrapping accessible label and localized text. The tool preserves
or adds one hidden `name=eventid`, `value=<existing Event owner ID>` field. No parallel binding table or
configuration exists. Runtime selects sessions from the presence of submitted fields named by session
IDs; unchecked native checkboxes submit no field. The legacy mirror generates those names dynamically.
Explicit controls do not depend on legacy loop recompilation.

Mutations accept inactive neutral form prototypes only. Form providers, actions, mixed/dynamic context,
script/embed ownership and submit controls left enabled in the planned result are rejected. Active
native forms and mirror templates are inspection-only. The tool never sets `formType=event_registration`, enables submits,
rewrites personal fields/consent, touches Event/session metadata or capacities, sends email, creates
registrations or publishes. Owner/admin access, root/page ownership, canonical Event/session membership,
full identity evidence, unique bindings and source CAS are required.

This prepares session controls, not a working registration form. Later activation needs separately
authorized canonical handler/semantic-form configuration, `eid` owner routing and correctly named
personal inputs. Do not rely on seat limits until `elems_get_event_registration_readiness` verifies the
exact protected admission barrier and a compatible Runtime.

## Dynamic native Event session selector (MCP 1.61.0)

Use this opt-in preset when Events must own session labels, schedules, membership and order.
Existing explicit checkboxes and eventMirror forms are never migrated automatically.

1. Read `elems_get_event_session_selector` for an owned Website/Page/Event/form. It returns canonical
   localized choices, inspected wrapper IDs and exact `replace_child_ids`, bounded style slots,
   inactive-submit state and actual compiled draft/published choices with diagnostics.
2. Choose one existing wrapper containing only the session-selection UI. Validate with
   `elems_validate_event_session_selector`: fresh root/revision, `selector_id`, `form_id`, `event_id`,
   `preset: native_event_sessions`, `mode: inactive` and the exact complete `replace_child_ids`.
   Replacement is explicit; personal fields, consent, unrelated interactive children, mixed/dynamic
   context, mirrors, active form providers and enabled submits are rejected. Empty wrappers use `[]`.
3. Pass that exact validated proposal to `elems_configure_event_session_selector`, then read back.
   Optional class slots are `row_classes`, `input_classes`, `label_classes`, `date_heading_classes`
   and `group_classes`; the selected wrapper's own content/classes/attributes are preserved.
   Do not store session labels, timestamps, membership or date groups in editable form children.
4. Manage sessions only with the canonical Events workflow. `localized_titles` changes title markers,
   `order` sets deterministic selection order without moving agenda cards, and `retired: true`
   removes selectable choices while retaining source/session identities and registrations. Include
   every existing session identity; omission/deletion is still forbidden.
5. Publication is separate and deliberate for each locale. Source saves generate drafts only.
   `regeneration_required` needs readback and draft recovery, never stale replay.

The ordinary compiler creates accessible unchecked checkbox/label pairs, canonical eventItem names,
unique selector/session DOM IDs, localized titles and local date/time headings with explicit IANA/DST
semantics. One existing hidden eventid is retained. No independent session IDs, label/date copies,
raw functionData, commands, new registration mechanism or Runtime mirror loop is exposed.

A scope-validated generated snapshot accompanies each compiled page artifact. Public rendering and
registration validation use the last published page/locale snapshot; preview rendering uses the draft.
Hidden eventchoices revision tokens reject stale selections, wrong Event owners and retired/unknown
session IDs before registration side effects. Draft generated configuration cannot activate the form. Legacy
unconverted pages retain their previous behavior. Both retained Runtime releases must understand the
snapshot contract before real conversions.

Preparation preserves disabled submits and never sets formType=event_registration, publishes, edits
capacity, creates registrations or sends mail. Later live registration requires separately authorized
semantic-form/handler setup and acceptance of the relevant admission safety. A Runtime with the protected admission barrier enforces published capacities atomically;
readiness must verify the exact barrier and compatible Runtime before activation. No existing website is converted as a side effect of installing this capability.

## Auth/account presets

For storefront login, registration, logout, passwords, session branches, current-user email,
orders and downloads, use `elems_configure_auth_account` on an exact inspected behavior target
and fresh hash. New sections use the `auth_account` validation/import profile. Password forms: `elems://docs/functions`.

Supported configuration presets are `login_form`, `register_form`, `logout_form`,
`password_reset_request_form`, `password_reset_form`, `change_password_form`, `authenticated_only`, `unauthenticated_only`, `current_user_email`, `orders_source`, `orders_loop`,
`order_detail_source`, `order_field`, `downloads_source`, `downloads_loop`, `downloads_empty`,
`downloads_next_page_link`, `downloads_previous_page_link`, `download_field`,
`order_item_downloads_loop`, `order_item_has_downloads`, `order_downloads_loop`, and
`order_has_downloads`.

Downloads presets (`elems://docs/commands`): `downloads_source` (optional `per_page`, `page_param`,
`order_detail_path`, `identifier_param`), `downloads_loop`, and `download_field` per row value;
`download_link` renders only while access is active. Under `order_detail_source`, use the
`order_item_*` presets in an item row or `order_has_downloads`/`order_downloads_loop`.

Registration accepts only the canonical website-scoped inputs exposed by the profile and preserves
the existing validation, generated account-access email, session login, and cart merge behavior. It
does not accept a password field, arbitrary endpoint, redirect, credentials, tokens, cookies, Client
identity, or session data. Account visibility uses server-rendered `loggedIn` conditions and
session-scoped providers. Purchased-resource lists use the posts function with
`access_mode="granted"`.

## Passive HTML Embed

Raw HTML is not a structural import input. To use a supported passive embed, create/identify a safe
container, inspect `html_embeds[]`, and call `elems_set_html_embed` with its bare `mdid` and fresh
hash. Safe HTTPS iframes and passive container/link/image/picture/audio/video fragments are supported;
scripts, event handlers, `srcdoc`, executable URLs, Liquid, active/declaration tags, `object`, and
`embed` are rejected. The value is non-localized and draft-only.

## Owned JavaScript

`elems_update_element_javascript` can set or replace the complete `contentJavascript` source on one
explicitly inspected, ordinary page- or template-owned element. Raw source inspection is opt-in:
without `script_target_id`, `script_targets: []` is expected and does not prove that JavaScript
cannot be added. Select the exact `md:<mdid>:javascript` target using an mdid returned by the same
inspection. A selected element may have absent, null, or empty `contentJavascript`; ELEMS exposes that
state as an empty source with the hash of the empty string, so the MCP tool can populate it without a
new raw `<script>` element or Markup V1 script markup. The server checks ownership, size, syntax
without executing it, closing-script injection, and high-confidence secrets; modules, shared/prefab,
invalid, and unsafe targets remain blocked.

When an explicitly selected existing script is safe and secret-free but fails syntax validation,
`script_targets[]` still returns it with its current source and hash and `mutation_eligible: true`,
plus a `syntax_diagnostic` with a stable `classification`, a sanitized `message`, and `line`/`column`
only when the parser location is reliable. Classifications are `unexpected_end_of_input`,
`unexpected_token`, `invalid_or_unexpected_token`, and `syntax_error`. The diagnostic never includes
parser excerpts, token values, exception text, paths, or stacks. Repair the source through
`elems_update_element_javascript` using that exact fresh hash. Valid scripts have
`syntax_diagnostic: null`; unsafe, secret-bearing, shared, prefab, and module sources remain ineligible.

For a cart-owned script, the setter also accepts exactly `{{ elementFunction_cart._id }}` and
`{{ base_path }}`, plus the existing standalone `window.cart = {{ elementFunction_cart.cart | json }}`
line. These expressions are replaced with inert JavaScript identifiers for syntax validation. Other
Liquid expressions remain rejected; the cart expressions require the script owner to be a cart
function.

The element property is rendered by ELEMS as the element-owned `<script>` output. Raw `<script>` markup
being forbidden by Markup V1/HTML Embed is a separate concern.

JavaScript is owned by the `MdElement` that stores it. Do not mix unrelated components in one owner
or add website-specific platform/API behavior. Prefer functions and commands for generic runtime
capabilities. Preview and exercise meaningful interactive states after every script change.

## Canonical Event registration forms (MCP 1.62.0)

This is an opt-in workflow for an explicitly selected existing visual card with one native dynamic
Event session selector. It reuses the native `form` / `event_registration` handler, participant
storage and protected admission writer. Existing legacy forms and explicit checkboxes are unchanged.

1. Inspect with `elems_get_event_registration_form`. Supply owned `website_id`, `page_id`,
   `event_id`, `form_id` and optional locale. Inspect canonical controls, source root/revision,
   handler/submit state, compiled locale publications and activation blockers.
2. Validate and prepare using `elems_validate_event_registration_form` and
   `elems_prepare_event_registration_form`. Pass the fresh whole-source `root_id`/`revision`,
   exact participant input/label IDs, canonical field names and required flags, consent input/label
   IDs and required flag, the submit button and its plain text submit_label_id, localized active
   submit_labels, localized outcome messages and explicit confirmation
   policy. Supported fields are firstname, lastname, email (mandatory), company, occupation and
   country (optional unless explicitly required). Existing text/email inputs, labels, classes,
   IDs and layout are preserved. Consent uses one native checkbox named input_event_consent.
   Optional success_id/error_id target existing plain outcome elements; otherwise two minimal
   accessible conditional status elements are appended. No arbitrary commands/DOM/functionData.
3. Preparation sets a semantic POST form and Event association, binds native formInput commands,
   and disables submit. It saves source/drafts only. No publication, registration, mail or capacity
   mutation occurs. If generation fails, inspect and regenerate drafts; never blindly replay a
   stale preparation request. Confirmation mode none requires empty subject/introduction maps;
   required needs bounded plain localized subject/introduction text for every page-owned locale.
4. Inspect `elems_get_event_registration_readiness`. Activation requires an exact protected
   admission barrier, compatible admitted/warm Runtime slots, complete published selector membership,
   positive published and proposed selectable capacities, valid participant/consent/outcome
   bindings and email routing readiness when confirmation is required. Full positive-capacity
   sessions remain valid choices; admission rejects full selections atomically. Zero capacity
   prevents activation. This readiness is evidence, not permission to activate a client website.
5. Only with explicit client authorization, validate/stage active or prepared using
   `elems_validate_event_registration_activation` / `elems_set_event_registration_activation`,
   fresh source CAS, state and authorize_activation_change=true. This changes drafts only.
6. Read all locale drafts, then explicitly authorize `elems_publish_event_registration` with
   authorize_registration_publication=true, fresh source revision, and every owned locale's
   exact draft_revision (sha256:) and expected_published state. All locale artifacts are checked
   against canonical compilation and published atomically under protected admission gate, page and session locks.
   The existing visual card and inactive selector must already be published in every locale;
   when prepared drafts add classes, it promotes the generated immutable template CSS artifact in the same transaction as all locale page artifacts; template HTML, functions and revisions are not published.
   Publish design changes separately while the form contract remains unchanged, then revalidate.
   Activation prerequisites and booking floors are rechecked. Public behavior changes only after
   that commit. Deactivation follows the same explicit draft/publication workflow. Ordinary
   single-locale publication cannot activate/deactivate or change managed form contracts.

Published opt-in contracts include field/consent validation, localized precise outcomes and form
configuration in the existing generated page artifact. Draft generated configuration is never authority
for public activation or participant validation. The selector token also covers the published form
contract, so stale forms fail closed. Confirmation is optional, generic and localized; when required,
mail is queued only after a committed new admission, never an idempotent repeat or rejected selection.
Preparation/publication qualification creates no real participant or email. Rollback uses existing
protected release/gate workflows and fails closed; both retained Runtime paths must understand the
opt-in publication contract before customer preparation.
