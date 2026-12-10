# imaginalvision.com — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| vendor | Cloudflare Pages, project `imaginalvision`, deployed by direct upload with wrangler | hosts imaginalvision.com | Cloudflare account; the account id is a placeholder in README.md:11 | not connected to GitHub: merging to main ships nothing (README.md:7); main sat undeployed from April 5 to November 10 2026 (README.md:15) | live | a Pages-capable Cloudflare API token from the vault (README.md:11-12); vault item name not in repo | unclear |
| vendor | Google Fonts stylesheet (fonts.googleapis.com); best fit for tier, it is a public font host | typography on the served page imaginal-vision-precision.html | none named | none named in repo | live | none named in repo | yes: a public stylesheet link with no credential named (imaginal-vision-precision.html:8) |

## Where this came from

- Cloudflare Pages project and direct-upload deploy: README.md:3, README.md:7, README.md:11-12, README.md:15, README.md:17.
- Google Fonts link: imaginal-vision-precision.html:8; docs/brainstorm/index.html:8.

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
