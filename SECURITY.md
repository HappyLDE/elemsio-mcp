# Security

## Authorization guarantee

An authenticated non-administrator may discover, inspect, create, or mutate only resources granted
to that ELEMS user by the normal ELEMS authorization model. Supplying or guessing a website, entity,
page, template, media, product, or content identifier does not grant access.

Named MCP tokens inherit the creating user's permissions. A token never grants more than the user
who created it holds, and never grants platform-administrator rights to anyone who is not one.

Current exception: a token created by an ELEMS platform administrator currently carries that
administrator's platform support access, so it can reach every website and Entity, and
`elems_list_account_entities`, `elems_list_websites` and `elems_find_website` return every one. This
support path is temporary and every use of it outside a normal membership is audited, including
which kind of credential was used. It will be replaced by a separate, explicitly authorized and
audited support-access mechanism; ordinary MCP tokens will then follow Entity membership and
explicitly granted permissions only.

A user can list and revoke only their own named MCP tokens. A new MCP token can be created only from
a signed-in ELEMS account session, never with an MCP token.

## Credential handling

- Create and revoke personal MCP tokens only from the signed-in ELEMS account interface. Never
  extract or reuse the browser's ELEMS sign-in credential for client setup.
- Store MCP tokens in a password manager and inject them through `ELEMS_MCP_TOKEN`.
- Never commit tokens or paste them into issue reports, logs, screenshots, or chat messages.
- Revoke a token immediately if it may have been exposed.
- Prefer a dedicated ELEMS user when operational separation is needed.

## Reporting a security issue

Do not open a public issue containing credentials, personal data, or exploit details. Contact ELEMS
through its normal private support channel and include only the minimum information needed to
reproduce the issue.
