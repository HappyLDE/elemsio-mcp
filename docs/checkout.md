# ELEMS Modern V2 Native Ecommerce Checkout

This document describes how a Modern V2 storefront cart and checkout work in Runtime and what MCP
can and cannot currently author for them: add-to-cart, quantity changes, item removal, and the
checkout actions. It separates confirmed platform behavior from page details that an agent must
verify on the target website before reusing or reproducing a checkout.

## Confirmed behavior

### It is a normal Modern V2 page

A storefront checkout is typically an ordinary published `page` at a slug such as `/checkout`, with
`system_page_type` unset and a normal effective template. Its route is not a reserved checkout route:
Runtime handles unmatched GET and POST paths with the generic page handler, resolves the
website/domain and locale, then resolves the path slug against the website's pages and its
translation for the selected locale.

For a Modern V2 page, Runtime loads the effective template and the published page/template element
functions, builds their runtime data contexts, and renders the published page and template content.
Both page-owned and template-owned functions are supported. Which owner contains a particular
website's checkout form must be confirmed by inspecting that website.

### Checkout uses existing ecommerce functions

Runtime recognizes these generic function types for checkout:

- `cart` reads and hydrates the website's current cart and payment configuration;
- `shippingCountries` supplies the country options used by checkout shipping UI;
- `paymentMethods` and `checkoutPaymentMethods` supply the configured checkout payment methods.

A common composition places a template-owned `cart` function on a shared cart section, with a
“Checkout” button that is a regular anchor to `{{ base_url }}/checkout` rather than a checkout
function. There is no dedicated `checkout` function type or checkout preset in the Runtime or MCP
function allowlists (see `elems://docs/functions`).

### Runtime supplies shared checkout JavaScript and server actions

Runtime appends shared storefront checkout JavaScript. The script activates when rendered content
contains one of the recognized hooks below; it then manages checkout UI state and sends actions to
Runtime. This is generic storefront support; a checkout page does not need its own script for it.

Recognized activation markers include:

- `checkout-stripe-payment-element`
- `create_stripe_payment_intent`
- `shipping-zone-rate-options`
- `checkout-discount-code`

The script also looks for checkout regions such as `.checkout-payment-section`,
`.checkout-stripe-start-btn`, `.checkout-dynamic-shipping-section`, `.checkout-paypal-wrapper`,
`#checkout-paypal-buttons`, and `.checkout-dev-payment-wrapper`. Guest/client checkout roots and
customer, shipping, billing, payment, and shipping-rate controls are queried by the shared code.
These are Runtime integration hooks; this list is not a complete required page schema, and not every
hook is required on every checkout.

POST requests are routed through the same generic page handler. Runtime uses the submitted element
identifier (`eid`) to find the owning function and dispatches `cart_action` for a `cart` provider.
Existing handlers include `set_guest_checkout_details`, `get_checkout_cart`,
`set_shipping_zone_rate`, and payment actions such as `create_stripe_payment_intent` and
`create_paypal_order`/`capture_paypal_order`. Server-side cart, shipping, and payment checks remain
authoritative.

### Cart and locale context are preserved by Runtime

For a guest, checkout reads the cart identifier from the existing Runtime session and selects a
guest cart belonging to that website. For a signed-in client, it first checks the session cart for
that client, then falls back to a cart scoped to the current website. The checkout route does not
itself create a replacement cart. The same website session continues across locale-prefixed routes.

Runtime derives `base_url` from the selected locale and website/domain defaults. A template link to
`{{ base_url }}/checkout` therefore keeps the checkout path in the current locale context.

## Cart actions

Every cart action is a `POST` to the **current page URL** (path and query, for example
`window.location.pathname + window.location.search`). There is no separate cart endpoint. The body
carries `eid`, the mdid of a `cart` provider element, and `cart_action`; form-encoded and
`multipart/form-data` bodies both work. Runtime resolves `eid` against the Website's compiled element
functions, so the provider may be on the current page or in its effective template, but it must be a
compiled `cart` provider. Send `Accept: application/json` and `credentials: "same-origin"`; the cart
belongs to the visitor's Runtime session, which is the same for guests and signed-in clients.

| `cart_action` | Other fields | Success response | Notes |
| --- | --- | --- | --- |
| `add` | `product_variant_id`, `quantity` (1–1000, default 1) | `{ cart, cartItem }` | Sets the line quantity when the variant is already in the cart; it does not add to it |
| `set_quantity` | `cart_item_id`, `quantity` (1–1000) | `{ cart }` | Outside 1–1000 returns `invalid_quantity`; the current quantity changes nothing; use `remove` instead of 0 |
| `remove` | `cart_item_id` | `{ cart }` | Removes one cart line |
| `get_checkout_cart` | none | `{ cart }` | Recalculated, display-ready cart, or `{ cart: null }` when the visitor has none |
| `apply_discount_code` / `remove_discount_code` | `discount_code` / `cart_discount_id` | `{ cart }` | Server-validated promotion codes |
| `set_guest_checkout_details` | `input_*` customer and address fields | `{ cart }` | Saves the contact and shipping details used for shipping and payment |
| `set_shipping_zone_rate` | `shipping_zone_rate_id` | `{ cart }` | Selects one quoted shipping rate |
| `get_payment_config` | none | `{ payment }` | Enabled providers and their public keys only |

`set_guest_checkout_details` reads `input_`-prefixed field names, for example `input_email`,
`input_firstname`, `input_lastname`, `input_phone_number`, `input_street`, `input_street_info`,
`input_city`, `input_state`, `input_zipcode`, and `input_country_code`. Card payment uses
`create_stripe_payment_intent` (its response carries the client secret, the publishable key and the
connected account, which must be passed to Stripe.js as `stripeAccount`) and then
`finalize_stripe_payment` with `payment_intent_id`; PayPal uses `create_paypal_order` and then
`capture_paypal_order` with `paypal_order_id`. When the Website cannot take online payments, payment
actions answer `402` with `code: "subscription_required_for_online_payments"`, and
`get_payment_config` answers `200` with `{ payment: { available: false, code } }`.

Most failures return a non-2xx status with an `error` code, for example `cart_item_not_found` (404),
`checkout_selection_locked` (the cart already has a pending order: 409 from `set_quantity` and
`remove`, 417 from `add`), `invalid_quantity` and other quantity or availability codes (417 or 422),
and `account_required` (403) when the Website requires an account to check out. Some actions, such as
`set_shipping_zone_rate`, answer `200` with an `error` field instead. Treat a non-2xx response, a body
with `error`, or a response without the expected `cart` as a failure. Prices,
totals, stock, shipping, and payment are always recalculated on the server; never send or trust
client-side amounts. The `cart` returned by `add`, `set_quantity`, and `remove` is not guaranteed to
carry every formatted display value: re-read it with `get_checkout_cart`, or reload the page so the
server-rendered cart bindings refresh.

## Authoring add-to-cart, quantity, and remove

These flows reuse the existing `cart` provider, cart commands, and owned JavaScript. No new function,
command, or endpoint is involved.

1. **Provider.** Inside the `product` provider scope of a product page, choose a static wrapper (for
   example the add-to-cart row) and give it `functionType: "cart"` with `elems_update_element` in
   behavior mode. On a cart page, put the `cart` provider on the section that holds the item list
   and totals.
2. **Bindings before the script.** Set every command first. Once the wrapper owns a script, it and
   the elements the script queries become `target_owns_script` / `runtime_script_target` and their
   behavior is no longer MCP-editable.
   - Add-to-cart button: `productDefaultVariantId: "prop:value"` renders the product's default variant
     id into the button's `value`. This binding exposes the default variant only.
   - Cart lines: put `cartItems: "loop:"` on a wrapper such as an `article` or `div`, with
     `cartItemId: "prop:data-cart-item-id"`. Inside it, bind `cartItemName`, `cartItemPriceFormatted`,
     `cartItemTotalFormatted`, `cartItemImageUrl` (`prop:src` on an `img`) and
     `cartItemQuantity: "prop:value"` on a number `input`. Use `if:cartIsEmpty` / `if:cartHasItems`
     for the empty and filled states, and `cartSubtotalFormatted` / `cartTotalFormatted` for totals.
3. **Owned script.** Add the script to the `cart` element itself with
   `elems_update_element_javascript`. Read the provider id from `{{ elementFunction_cart._id }}`, for
   example `var cartElementId = "{{ elementFunction_cart._id }}";`. Besides `{{ base_path }}` and the
   standalone `window.cart = {{ elementFunction_cart.cart | json }}` line, it is the only Liquid the
   setter accepts in a cart-owned script.
   - Add to cart: read the button `value`, check it is a positive integer, and `POST` `eid`,
     `cart_action=add`, `product_variant_id` and `quantity`. Because `add` sets the line quantity, read
     the current line first with `get_checkout_cart` (`cart.items[].product_variant_id` and
     `quantity`) and send the sum when the variant is already in the cart.
   - Quantity: on `+`, `-`, or an input change, `POST` `set_quantity` with the line's
     `data-cart-item-id` and the new quantity; send `remove` when it would drop below 1.
   - Remove: `POST` `remove` with the line's `data-cart-item-id`.
   - Disable the control while a request is pending, show a localized message on failure, and reload
     (or re-read with `get_checkout_cart`) after a successful change.
4. **Preview.** Check the draft preview with an empty cart, one line, several lines, a quantity
   change, a removal, and an unavailable product, in every active locale.

Script safety rules from `elems://docs/forms` apply: a bare tag name passed to a DOM query in a page
script marks matching elements as script targets, classes used only inside scripts are not in the
compiled CSS, and the literal closing body tag must never appear in a script.

## Locale-aware cart and checkout links

Do not hardcode `/cart`, `/checkout`, or locale prefixes in anchors or scripts. Create a menu item
whose destination is the cart or checkout Page (`destination_type: "page"`, see
`elems://docs/menus`) and render it with a native menu provider: the anchor's `href` then follows the
current locale and later slug changes. When a script needs the URL (for example a "View cart" link in
the add-to-cart message), read the `href` of that rendered menu link instead of writing a path. When
the link must stay visible regardless of a cart condition, render it unconditionally (hidden if
needed) and reuse its `href` from the script.

## Verify before reuse

- `elems_get_page` can confirm that a checkout page exists and is published while
  `elems_get_page_elements` still returns `PAGE_NOT_FOUND`. In that case the template may be
  inspectable, but the page's exact V2 element tree is not.
- `PAGE_NOT_FOUND` is MCP's normalized error for page-content errors. It does not mean the published
  Page record or rendered `/checkout` route is absent.
- Until a readback succeeds, the checkout's element ownership, markup tree, form shape, and any
  page-specific JavaScript are unverified. Do not infer them from another website.
- Do not create a new checkout `functionType` or a checkout preset; none exists.

## Merchant new-order notifications

A Modern V2 storefront order emails the merchant a "new order" notification. Orders placed through a
Legacy payment widget keep their own merchant email and have no notification record.

`elems_list_order_merchant_notifications {website_id, status?, order_id?, page?, limit?}` is
read-only. It lists, newest first, whether each order's notification was accepted by the ELEMS mail
service, delivered to the receiving mail server, is still in progress, or hit a problem. Use it to verify a launch or a
reported missing order email; it never sends, resends, or retries anything.

- `status` filters by group: `all` (default), `in_progress`, `accepted`, `delivered`, or `problem`.
  Each row's own `status` is finer: `pending`, `sending`, `retrying`, `sent`, `delayed`, `delivered`,
  `bounced`, `failed`, `unknown`, or `no_recipient`. `order_id` narrows to one order. `page` starts at
  1; `limit` is 1-50 (default 20).
- Each row has the order id and identifier, `status`, its `group`, the merchant recipient and where
  it came from, the attempt count, timestamps, a delivery code, redacted detail and delivery target
  when known, the last error code, the next attempt time, and `tracking` (`tracked` or `untracked`).
  `counts` summarize every row in scope and ignore the `status` filter.
- `delivered` means the receiving server accepted the message, not that it reached the inbox.
- `no_recipient` means the merchant has no orders email, support email, or usable Website email. The
  merchant must set one in their own settings; MCP cannot. `elems_update_account_entity`'s
  `contact_email` and `billing_email` are not used. The recipient is chosen when the order is
  created, so a new email applies only to later orders and nothing is resent.
- Results are scoped to the resolved website and its own Entity. Orders created before the feature
  have no row; an empty list is not an error.

## Known MCP limitations

MCP can create a non-root Modern V2 draft page using an existing website-owned template, initialize
active locales, insert/import supported static structure, and update allowlisted element behaviors
and commands with compare-and-set values. Page insertion/import is normally static-only; behavior is
configured through inspected canonical targets. The published checkout is never created by the page
creation operation alone.

When a checkout page's V2 content cannot be read through MCP, MCP cannot provide a verified tree to
reuse, and its error normalization does not distinguish an absent Page from unavailable content.

MCP supports native Page-ID destinations for menu items (see `elems://docs/menus`), and that is
the supported way to author a locale-aware cart or checkout link (see "Locale-aware cart and checkout
links" below). Ordinary page/template anchors have localized href editing, but no structured Page-ID
destination that Runtime can resolve in the current locale. An existing `{{ base_url }}/checkout`
anchor is not a reusable native page-reference operation in MCP.
Do not substitute hardcoded locale URLs in anchors or scripts, or claim that an ordinary anchor is
safely connected across locales.

See also `elems://docs/pages`, `elems://docs/functions`, and `elems://docs/commands`.

## Authoring guidance

1. Inspect the target website's checkout page and effective template through MCP. If the page's V2
   content is unreadable, stop and report that limitation rather than guessing its structure.
2. When readable, verify the exact checkout tree, behavior ownership, form/action bindings, and
   whether the page has its own scripts. Document and rely only on what readback confirms.
3. Only then assess whether existing static structure and native function operations can reproduce
   that verified composition on another website. Preview empty and populated carts, shipping and
   payment states, and each active locale before treating a reproduction as safe.

Until those checks pass, do not claim that a checkout can be reproduced safely on another website.
A native cart can be confirmed independently, but the checkout page structure and a locale-aware
link from a cart drawer to the checkout page require separate verification.

Keep loops off void elements (`img`, `input`, `br`, `source`, …): a void element has no closing tag
to end a loop on, so MCP rejects a new loop there with `loop_on_void_element`. Loop a wrapper and
put the image or input inside it (see `elems://docs/commands`). A section replacement that would keep
an existing looped void element is rejected the same way; restructure it with the wrapper.
