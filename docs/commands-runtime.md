# Commands and Runtime Expressions

Load this resource for runtime values, loops, or conditional rendering. Commands are allowlisted
metadata compiled by ELEMS; they are not arbitrary Liquid or JavaScript.

## Representation

An element's `commands` is a flat string map. In behavior updates the keys are command names such as
`websiteName` or `if:loggedIn`. In behavior-capable Markup V1 they appear as `cmd.<name>` attributes:

```text
0 div "Account" cmd.if:loggedIn=""
  1 span "Email" cmd.userEmail=""
```

The value is either empty or a pipe-separated list of allowlisted parameters:

- `loop:` repeats that element and its subtree over the command's runtime collection.
- `prop:<attribute>` writes the runtime value to an allowlisted attribute instead of text.
- On a conditional command, `append:<literal>` appends to a property and `value:<literal>` replaces it.
- `name:<field>` is accepted only for canonical form-input/check-state bindings.
- `size:<variant>` selects an allowed image size where supported.
- `if:<condition>` and `unless:<condition>` wrap the element, or conditionally affect `prop`.

Commands resolve within runtime scopes established by the relevant `functionType` and loop. Place a
provider on the containing component, its collection-loop command on the repeated child, and
item-value commands inside that repeated subtree. Do not reference a value outside its provider/loop
context. Nested loops follow the documented hierarchy (for example menu -> submenu or product variant
name -> values).

```text
0 nav "Locales" fn="locales"
  1 a "Locale option" cmd.localeItems="loop:" cmd.localeUrl="prop:href" cmd.localeLang="prop:lang" cmd.if:localeIsCurrent="prop:class|append:font-bold"
    2 span "Code" cmd.localeCode=""
```

For locale selectors and product price bindings, prefer their dedicated tools rather than composing
raw commands.

## Shipping address item ID

Inside an authenticated `shippingAddresses` provider, bind an address ID to a `data-*` attribute on
the repeated item or one of its descendants:

```text
0 div fn="shippingAddresses"
  1 article cmd.shippingAddresses="loop:" cmd.shippingAddressItemId="prop:data-shipping-address-id"
```

The command resolves only the current `elementFunctionShippingAddressItem.id`, applies HTML escaping,
and requires the active provider and loop scope. It accepts only `prop:data-*`; arbitrary Liquid and
other attribute targets are rejected.

## Customer order history

Inside a page-owned `clientOrders` provider, `clientOrdersHasNextPage` / `clientOrdersHasPreviousPage`
guard pagination links whose `href` is bound with `clientOrdersNextPageUrl` / `clientOrdersPreviousPageUrl`
(`prop:href`). The Runtime builds these relative URLs from the current page and the provider's
`pageParam`. Inside a `clientOrderDetail` provider, `clientOrderDetailFound` shows the signed-in
customer's requested order; `clientOrderDetailNotFound` is true only when an order identifier was
requested and no order of that customer matched, so another customer's order is indistinguishable from a
missing one. It is also true for a signed-out request that carries an identifier, so place it inside an
`if:loggedIn` branch. `clientOrderDetailMissing` remains true whenever no order is shown.

```text
0 div "Orders" fn="clientOrders"
  1 a "Newer orders" cmd.if:clientOrdersHasPreviousPage="" cmd.clientOrdersPreviousPageUrl="prop:href"
  1 a "Older orders" cmd.if:clientOrdersHasNextPage="" cmd.clientOrdersNextPageUrl="prop:href"
```

## Customer downloads

A page-owned `client_downloads` provider lists the signed-in customer's purchased digital files,
paginated like `clientOrders` (`perPage`/`limit` up to 50, `pageParam`). Loop rows with
`clientDownloads`; bind `clientDownloadTitle`, `clientDownloadFilename`, `clientDownloadSizeFormatted`,
`clientDownloadMimeType`, `clientDownloadPurchasedAt`, `clientDownloadOrderIdentifier` and
`clientDownloadStatusFormatted` as content, `clientDownloadCoverUrl` as `prop:src` (guarded by
`clientDownloadHasCover`), and `clientDownloadUrl` / `clientDownloadOrderUrl` as `prop:href`. Guard the
download link with `clientDownloadAvailable`: an ended (refund, dispute) or suspended grant has no
download URL and shows its neutral status under `clientDownloadUnavailable`. The download URL is a
same-origin account route; it never contains a signed storage URL. `clientDownloadLabel` is ready link
text in the page language with the file format when it is known (for example "Download PDF" or
"Descarcă ZIP"), so one row design fits every file type. `clientDownloadOrderUrl` is empty
unless the provider sets `orderDetailPath` (and optionally `identifierParam`, default
`orderIdentifier`) to the account order-detail page. Prefer the `elems_configure_auth_account`
downloads presets.

Inside a `clientOrderDetail` provider the same row fields are available for the order's files:
`clientOrderItemDownloads` loops the current order item's downloads (inside a `clientOrderItems` row,
guarded by `clientOrderItemHasDownloads`), and `clientOrderDetailDownloads` loops every download of
the order (guarded by `clientOrderDetailHasDownloads`).

```text
0 div "Downloads" fn="client_downloads"
  1 p "No downloads yet" cmd.if:clientDownloadsEmpty=""
  1 div cmd.clientDownloads="loop:"
    2 span cmd.clientDownloadTitle=""
    2 a "Download" cmd.if:clientDownloadAvailable="" cmd.clientDownloadUrl="prop:href" cmd.clientDownloadLabel=""
    2 span cmd.if:clientDownloadUnavailable="" cmd.clientDownloadStatusFormatted=""
0 div "Order" fn="clientOrderDetail"
  1 div cmd.clientOrderItems="loop:"
    2 div cmd.if:clientOrderItemHasDownloads=""
      3 div cmd.clientOrderItemDownloads="loop:"
        4 span cmd.clientDownloadFilename=""
        4 a "Download" cmd.if:clientDownloadAvailable="" cmd.clientDownloadUrl="prop:href"
```

## Free content

A website can give one resource, or a whole bundle through its root, away without a payment. Nothing is
free by default. `elems_resource_hierarchy` turns it on: `inspect_free_access` returns the current
settings and `configure_free_access` sets `enabled` (signed-in customers may claim it) and
`grant_on_registration` (every new customer also receives it), with the `expected_revision` just read,
or 0 for a resource that was never configured. Content named by any product is refused, and a free
resource cannot be added to a product. Turning it off stops new grants and keeps those already given.
An administrator can revoke one customer's free grant; claiming again does not restore it.

The claim button is a form whose resource is fixed by the page author; a visitor never chooses it.
Prefer the `elems_configure_auth_account` preset `claim_free_resource_form` with `resource_id`.
`formSuccess` is true after the claim and whenever the customer already has the content; `formError` is
true when it is not available. Signed-out visitors need a register or login link instead.

```text
0 div "Free pack"
  1 form "Claim" method="POST" fn="form" fnData.formType="claim_free_resource" fnData.resourceId="<24-hex id>" cmd.if:loggedIn=""
    2 p "Unavailable" cmd.if:formError="" text.en="This content is not available."
    2 a "Open" href="/en/course" cmd.if:formSuccess="" text.en="Open"
    2 button "Submit" type="submit" cmd.unless:formSuccess="" text.en="Add to my account"
  1 a "Register" href="/en/register" cmd.unless:loggedIn="" text.en="Create a free account"
```

## Current command allowlist

The following names are the external behavior validator's complete current allowlist. A name being
allowlisted does not create its required function, catalog object, session, cart, or content source.

<!-- public-commands:start -->
```text
append websiteName templateCssUrl formInput userEmail currentYear pageTitle pageMetaDescription
pageOgImage localeCode localeName localeUrl localeLang localeHrefLang localeIconUrl localeIsCurrent
currentLocaleCode currentLocaleName currentLocaleIconUrl localeItems menuName menuItems menuItemName
menuItemUrl menuItemIcon menuItemHasIcon menuItemHasChildren menuSubItems menuSubItemName menuSubItemUrl
menuSubItemIcon menuSubItemHasIcon menuSubItemHasChildren
menuSubSubItems menuSubSubItemName menuSubSubItemUrl collectionName productsCollectionName
productsCollectionItems productsCollectionItemProductName productsCollectionItemMetaDescription
productsCollectionItemProductPrice productsCollectionItemProductPriceCompare
productsCollectionItemProductDiscountAmount productsCollectionItemProductDiscountPercent
productsCollectionItemMainImageUrl productsCollectionItemUrl productsCollectionTotal
productsCollectionCurrentPage productsCollectionLastPage productsCollectionHasMultiplePages
productsCollectionHasNextPage productsCollectionHasPreviousPage productsCollectionNextPageUrl
productsCollectionPreviousPageUrl productsCollectionPaginationPages
productsCollectionPaginationPageNumber productsCollectionPaginationPageUrl
productsCollectionPaginationPageIsCurrent productSearchQuery productSearchResults productSearchEmpty
productSearchHasQuery productSearchMissingQuery productSearchHasResults productSearchTotal
productSearchCurrentPage productSearchLastPage productSearchHasMultiplePages productSearchHasNextPage
productSearchHasPreviousPage productSearchNextPageUrl productSearchPreviousPageUrl
productSearchPaginationPages productSearchPaginationPageNumber productSearchPaginationPageUrl
productSearchPaginationPageIsCurrent productSearchItemProductName productSearchItemMetaDescription
productSearchItemProductPrice productSearchItemProductPriceCompare
productSearchItemProductDiscountAmount productSearchItemProductDiscountPercent
productSearchItemMainImageUrl productSearchItemUrl productId productName productDescription
productLongDescription productBenefitsDescription productMetaDescription productPrice
productPriceCompare productDiscountAmount productDiscountPercent productMainImageUrl productUrl
productDefaultVariantId productImages productImageUrl productVariantNames productVariantName
productVariantValues productVariantValueId productVariantValueVal productVariantValueImage
productVariantValueImageUrl productVariantChosenValueId productVariantChosenValueVal
productVariantPreorderDate shippingCountries shippingCountryISOCode shippingCountryName countryCode
shippingAddressFirstname shippingAddressLastname shippingAddressFullName shippingAddressPhoneNumber
shippingAddressStreet shippingAddressStreetInfo shippingAddressCity shippingAddressState
shippingAddressCountry shippingAddressCountryCode shippingAddressZipcode shippingAddressIsDefault
shippingAddresses shippingAddressItemFirstname shippingAddressItemLastname shippingAddressItemFullName
shippingAddressItemPhoneNumber shippingAddressItemStreet shippingAddressItemStreetInfo
shippingAddressItemCity shippingAddressItemState shippingAddressItemCountry shippingAddressItemZipcode
shippingAddressItemId shippingAddressItemIsDefault shippingAddressItemIsInCart clientOrders clientOrdersHasItems
clientOrdersEmpty clientOrdersHasMultiplePages clientOrdersHasNextPage clientOrdersHasPreviousPage
clientOrdersTotal clientOrdersCurrentPage clientOrdersLastPage clientOrdersNextPageUrl
clientOrdersPreviousPageUrl clientOrderIdentifier clientOrderNumber
clientOrderDate clientOrderCreatedAt clientOrderStatus clientOrderStatusFormatted
clientOrderPaymentStatus clientOrderPaymentStatusFormatted clientOrderTotalFormatted
clientOrderCurrency clientOrderItemsCount clientOrderDetailFound clientOrderDetailMissing
clientOrderDetailNotFound
clientOrderDetailHasItems clientOrderDetailHasDiscounts clientOrderDetailIdentifier
clientOrderDetailNumber clientOrderDetailDate clientOrderDetailCreatedAt clientOrderDetailStatus
clientOrderDetailStatusFormatted clientOrderDetailPaymentStatus
clientOrderDetailPaymentStatusFormatted clientOrderDetailSubtotalFormatted
clientOrderDetailShippingAmountFormatted clientOrderDetailTotalFormatted clientOrderDetailCurrency
clientOrderDetailItemsCount clientOrderDetailShippingFullName clientOrderDetailShippingStreet
clientOrderDetailShippingStreetInfo clientOrderDetailShippingCity clientOrderDetailShippingState
clientOrderDetailShippingZipcode clientOrderDetailShippingCountryCode
clientOrderDetailShippingPhoneNumber clientOrderItems clientOrderItemTitle clientOrderItemVariant
clientOrderItemQuantity clientOrderItemPriceFormatted clientOrderItemTotalFormatted clientOrderItemImage
cartHasItems cartIsEmpty cartHasShippingAddress cartMissingShippingAddress cartHasShippingRates
cartMissingShippingRates cartShippingUnavailableForCountry cartItems cartItemsCount cartSubtotalFormatted
cartShippingAddressFirstname cartShippingAddressLastname cartShippingAddressFullName
cartShippingAddressPhoneNumber cartShippingAddressStreet cartShippingAddressStreetInfo
cartShippingAddressCity cartShippingAddressState cartShippingAddressCountry cartShippingAddressZipcode
cartShippingFormatted cartTotalFormatted cartItemId cartItemVariantId cartItemProductUrl cartItemImageUrl
cartItemName cartItemVariantName cartItemSelectedOptions cartItemQuantity cartItemPriceFormatted
cartItemTotalFormatted cartShippingRates cartShippingRateId cartShippingRateName
cartShippingRateDescription cartShippingRatePrice cartShippingRatePriceFormatted
cartShippingRateIsSelected paymentMethods checkoutPaymentMethods hasPaymentMethods paymentMethodKey
paymentMethodProvider paymentMethodName paymentMethodDescription paymentMethodIcon paymentMethodIsStripe
paymentMethodIsPaypal paymentMethodIsDevPayment paymentUnavailableMessage loggedIn urlParams formSuccess
formError formCaptchaFailed formClientExistsWithEmail formInvalidEmail formInvalidEmailOrPassword
formInvalidShippingCountry formItemIsChecked
formResetTokenInvalid formPasswordInvalid formPasswordMismatch formCurrentPasswordInvalid
clientDownloads clientDownloadsHasItems clientDownloadsEmpty clientDownloadsHasMultiplePages
clientDownloadsHasNextPage clientDownloadsHasPreviousPage clientDownloadsTotal
clientDownloadsCurrentPage clientDownloadsLastPage clientDownloadsNextPageUrl
clientDownloadsPreviousPageUrl clientDownloadTitle clientDownloadCoverUrl clientDownloadHasCover
clientDownloadFilename clientDownloadSizeFormatted clientDownloadMimeType clientDownloadPurchasedAt
clientDownloadOrderIdentifier clientDownloadOrderUrl clientDownloadUrl clientDownloadAvailable
clientDownloadUnavailable clientDownloadStatusFormatted clientDownloadLabel clientOrderItemDownloads
clientOrderItemHasDownloads clientOrderDetailDownloads clientOrderDetailHasDownloads
```
<!-- public-commands:end -->

Loop-capable commands are `productsCollectionItems`, `productsCollectionPaginationPages`,
`productSearchResults`, `productSearchPaginationPages`, `localeItems`, `menuItems`, `menuSubItems`,
`menuSubSubItems`, `shippingCountries`, `shippingAddresses`, `clientOrders`, `clientOrderItems`,
`cartItems`, `cartShippingRates`, `paymentMethods`, `checkoutPaymentMethods`, `productImages`,
`productVariantNames`, `productVariantValues`, `clientDownloads`, `clientOrderItemDownloads`, and
`clientOrderDetailDownloads`.

Conditional commands are the boolean/status subset accepted by inspection and validation, including
session (`loggedIn`), URL parameter checks, empty/has-items and pagination flags, form result flags,
cart/address/payment state, menu-child and menu-icon presence, locale current state, and compare-at/image presence.
The tool validator is authoritative for the exact subset and parameters.

## Common mistakes

- Do not put Liquid expressions in content, attributes, command values, or `functionData`.
- Do not invent command names, parameters, runtime variables, or nested objects.
- An empty command value means “render the bound value as content”; it does not mean missing setup.
- Only loop-capable commands accept `loop:` and only condition-capable commands accept `if:`/`unless:`.
- Never put `loop:` on a void element (`area`, `base`, `br`, `col`, `embed`, `hr`, `img`, `input`,
  `link`, `meta`, `param`, `source`, `track`, `wbr`). It has no closing tag to end the loop on.
  Behavior updates, markup validation, template insertion, and section replacements reject a new
  loop there with `loop_on_void_element`. Loop a wrapper (`div`, `li`, `article`, `picture`) and bind
  the void element inside it, for example `productImages: "loop:"` on a `div` around an `img` with
  `productImageUrl: "prop:src"`. A loop already stored on a void element stays inspectable and can be
  removed with the behavior tool.
- Conditional literals are bounded safe text and cannot contain markup, quotes, braces, or template syntax.
- Keep commands under the correct provider and loop scope; preview both populated and empty states when possible.
