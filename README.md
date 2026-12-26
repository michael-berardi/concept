# Concept

A team workspace you can open in a text editor. Pages, tables and boards live in plain Markdown. No export required.

**Back it up, search it or walk away with it: your content is already files, on your Mac or on your own server.**

[Website](https://paretocybernetics.com/projects/concept/) · [Guide](docs/guide.md) · [Host it yourself](docs/SELF-HOSTING.md) · [Releases](https://github.com/michael-berardi/concept/releases) · [Changelog](CHANGELOG.md)

<p align="center">
  <img src="docs/screenshots/page.png" alt="A page in Concept with its outline, links and a small graph" width="900">
</p>

## Why Concept

- **Files, not a locked database.** Pages and rows are Markdown with front matter, ready for your editor, scripts and [Retex](https://github.com/michael-berardi/retex) search.
- **Change a file anywhere and Concept picks it up.**
- **One person or a team.** A Mac app for your own folder, or a self-hosted web app with invitations, comments and folder permissions.
- **History on your terms.** Turn on Git sync to a repository you choose.

<p align="center">
  <img src="docs/screenshots/board.png" alt="A board of deals" width="440">
  <img src="docs/screenshots/mac.png" alt="The Mac app" width="440">
</p>

## Install

**On a Mac** (macOS 14 or newer): [download Concept](https://github.com/michael-berardi/concept/releases/latest/download/Concept-macos-universal.zip), unzip it and open the app.

**For a team,** on a computer with Git and Docker:

```sh
git clone https://github.com/michael-berardi/concept.git
cd concept
docker compose up -d
```

Create the first account before anyone else can reach the server, because it becomes the administrator. Read [Self-hosting](docs/SELF-HOSTING.md) before you put it online.

## First use

In the Mac app, choose **New Vault** and **CRM starter** for a ready-made customer tracker, or **Open Vault** for a workspace you already have. Edit a page or drag a card to another column, and the change is saved in your folder.

In the web app, open <http://localhost:8787> and create the first account.

## What you can do

- **Write linked pages** with properties, backlinks and, in the web app, a graph view.
- **Run tables and boards** for customers, projects or anything else, and drag cards to move them.
- **Work as a team** with invitations, comments and permissions for each folder.
- **Bring your Markdown** by putting files in the vault's Pages folder.
- **Pick a look** from six light and dark themes.
- **Update safely:** Mac updates are signed, and installing them automatically is your choice.

## Compatibility and limitations

- The desktop app is for macOS. Everyone else uses the self-hosted web app.
- Accounts, permissions and comments live in the server database, not in your files, so back up the whole data volume.

## Privacy

- No telemetry. Your pages stay in your folder or on your server, unless you turn on Git sync with a repository you choose.
- There is one anonymous update check a day. Turn it off in **Settings → Updates**, or [on the server](docs/updates.md) with `CONCEPT_NO_UPDATE_CHECK=1`.
- [PRIVACY.md](PRIVACY.md) has the details, including how to remove everything.

## More

[File format](docs/SPEC.md) · [API](docs/API.md) · [Updates](docs/updates.md) · [Build from source](docs/guide.md#develop) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE). Concept is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/concept/).
