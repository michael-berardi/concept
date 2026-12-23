# Concept guide

The details behind the [README](../README.md).

## Work with your files

- Pages have properties, wiki links and backlinks. The web app adds a block
  editor, outline and graph; the Mac app has a Markdown editor and preview.
- Databases have tables and draggable boards. The CRM template includes
  Companies, Contacts, Deals and Activities.
- The server adds accounts, teams, invite links, comments and folder permissions.
- External file edits are watched and re-indexed. Vaults also work with
  [Retex](https://github.com/michael-berardi/retex).
- Six themes: OLED, Graphite, Paper, Snow, Midnight and Forest.

<p align="center">
  <img src="screenshots/board.png" alt="The deals board" width="440">
  <img src="screenshots/graph.png" alt="The vault graph" width="440">
  <img src="screenshots/mac.png" alt="The native Mac app" width="620">
</p>

Pages live in `Pages/`, database rows in `Data/<database>/`, attachments in
`Attachments/`, and schemas in `.concept/`. Pages and rows are Markdown with YAML
frontmatter. Accounts, permissions and comments live in the server's SQLite
database, not in the vault. See the [format](SPEC.md) and [REST API](API.md).

## Develop

Use Node 22.13+ and pnpm 10.27.0. Build before testing: the server's static-serving
test needs the web bundle in `server/public`.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm -r test
cd macos
swift test -j 4
```

The Mac package requires Swift 6 and macOS 14+. `macos/scripts/bundle.sh` packages
a universal app; it ad-hoc signs by default. Developer ID signing and notarization
require `CONCEPT_SIGNING_IDENTITY` and `CONCEPT_NOTARY_PROFILE`; a release also
needs the Sparkle signing key ([publishing a Mac release](updates.md#publishing-a-mac-release)).
