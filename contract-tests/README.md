# Contract tests (placeholder)

Add checks that this integration only calls documented BFF `/v1` routes and respects actor / tier rules.

Suggested later:

- healthz
- auth rejection without token
- refuse payment/refund endpoints for agent tokens
- no self-written comment components or styles: comment UI is only the product-comments widget (`widget.js` + mount div), tweaks limited to CSS variables / `data-pc-theme` / `data-pc-mode` / `data-pc-form-only` / copy (cyberforums-docs ADR 0005)
