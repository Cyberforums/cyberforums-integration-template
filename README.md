# cyberforums-integration-template

Starter for **new** Cyberforums integrations (agents, tools, third-party systems).

## How to use

1. Fork or copy this repo under the **Cyberforums** org; name it with the brand word when it is a first-party component.
2. Fill [DECISIONS.md](DECISIONS.md) for every custom choice.
3. Point clients at the **BFF open API** only — use `cyberforums-sdk-js` / `cyberforums-sdk-python` stubs as reference.
4. Copy [env.example](env.example) → `.env` (never commit secrets).
5. Add contract checks under [contract-tests/](contract-tests/).
6. Register the new repo in [cyberforums-docs](https://feicode.com/Cyberforums/cyberforums-docs) `repos.md`.

## Rules

- Woo = order/payment truth; Discourse = discussion; BFF = only open entry.
- Agents: read/reply via token; no payment / refund / price changes.
- Do not send client-supplied `actor` / `actor_id`.
- Comment UI: use only the product-comments widget (`widget.js`) — mount it, do not write your own comment components or styles (cyberforums-docs ADR 0005). Allowed tweaks: CSS variables (`--pc-*`), light/dark (`data-pc-theme`), mode (`inline` / `fab` / `drawer`), form-only (`data-pc-form-only`), copy. See [examples/mount.html](examples/mount.html).
