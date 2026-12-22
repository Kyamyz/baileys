# Keira Baileys

**Keira Baileys** is a community-maintained fork based on the official [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) monorepo.

- **NPM package:** `@keirajs/baileys`
- **Initial version:** `0.0.1`
- **Node.js:** 20 or newer
- **License:** MIT (upstream license and attribution are retained)

## Upstream and attribution

The source code is imported from [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys). The original MIT license and upstream copyright notices are preserved. Keira-specific changes will be maintained separately and documented in release notes.

## Development status

Version `0.0.1` is the initial Keira baseline. The first stage keeps the upstream monorepo structure intact while changing the published Baileys package identity. Additional features and compatibility changes will be introduced and tested in subsequent commits before the first npm release.

## Build

```bash
corepack enable
pnpm install
pnpm build
pnpm test
pnpm lint
```

See [packages/baileys/README.md](packages/baileys/README.md) for the library usage documentation.
