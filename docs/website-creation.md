# Website Selection and Creation

Load this resource when selecting an account website or creating a new one.

## Normal external-user flow

```text
create/sign in to ELEMS account
-> create a personal MCP/API token
-> connect to https://api.elems.io/mcp with ELEMS_MCP_TOKEN
-> elems_list_websites or elems_find_website
-> elems_create_website only when the user explicitly requests a new site
-> retain returned website_id -> elems_get_context
-> list/create pages and continue with focused authoring resources
```

`elems_list_websites` returns only websites accessible to the authenticated account.
`elems_find_website` searches that same authorized set by name, domain, identifier, or exact ID and
returns a small candidate list when ambiguous. Do not guess or ask the user for an internal ID that
these tools can resolve.

`elems_create_website` accepts a bounded name and optional `entity_id`, managed subdomain, locale, and
country hints. It accepts no owner or user identity, arbitrary custom domain, privilege, subscription,
or publication override.

`entity_id` names the business entity the website belongs to. An account that can create websites in
one entity only may leave it out. With several, the tool returns `ENTITY_SELECTION_REQUIRED` with
their `entity_ids` and creates nothing: read the names with `elems_list_account_entities`, ask the
user which one, and retry with its `entity_id`. Never guess, and do not assume the primary entity. The
result names the entity used in `entity`; tell the user.

The authenticated user can manage the new website and keeps the role they already
have in the business entity: creating a website never makes anyone an owner. `owner_access.type` in the
result is `owner` for an entity owner and `admin` for everyone else; both can continue with the steps
below. Existing cooldown, blueprint, locale, domain, and product rules remain authoritative.

Success is returned only after the new website is selectable through the authenticated website
lookup. Keep its `website_id` as working scope, call `elems_get_context`, inspect active locales and
the default/effective template, then use the normal page and element tools. Creating a website does
not create arbitrary templates, publish content, or bypass account restrictions.

If creation is blocked, report the server's sanitized account/capability limitation. Do not choose a
different owner, invoke admin operations, or work around the normal creation flow.
