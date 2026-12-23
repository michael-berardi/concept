# Concept

Concept is a shared workspace for pages, tables and boards. Your pages and table rows are ordinary Markdown files that you own.

[Website](https://paretocybernetics.com/projects/concept/) · [Download for Mac](https://github.com/michael-berardi/concept/releases/latest/download/Concept-macos-universal.zip) · [Host it yourself](docs/SELF-HOSTING.md) · [Changelog](CHANGELOG.md)

<p align="center">
  <img src="docs/screenshots/page.png" alt="A page in Concept with its outline, links and a small graph" width="900">
</p>

Most workspace apps keep your pages in their own database. In Concept, you can open your pages with any text editor, search them, back them up and take them with you. Use the Mac app with a folder on your computer, or run the web app on your own server for a team.

## Install

**On a Mac:** you need macOS 14 or newer. [Download Concept](https://github.com/michael-berardi/concept/releases/latest/download/Concept-macos-universal.zip), unzip it and open the app.

**For a team:** on a computer with Git and Docker, run:

```sh
git clone https://github.com/michael-berardi/concept.git
cd concept
docker compose up -d
```

Create the first account before anyone else can reach the server, because it becomes the administrator. Read [Self-hosting](docs/SELF-HOSTING.md) before you put it online, and back up the whole data volume, not just the pages.

## First use

In the Mac app, choose **New Vault** and **CRM starter** to make a customer tracker, or **Open Vault** for a workspace you already have. Edit a page or drag a card to another column, and the change is saved in your folder. To add your own Markdown files, put them in its Pages folder.

In the web app, open <http://localhost:8787> and create the first account.

## What it does

- **Pages** that link to each other, with properties and a list of what links back.
- **Tables and boards** for customers, projects or anything else. Drag a card to move it.
- **Teams**, in the web app, with invitations, comments and permissions for each folder.
- **Git sync**, so you have a history and can work in several places.
- **Your own tools.** Edit the files in another program, and Concept picks up the change. [Retex](https://github.com/michael-berardi/retex) can search them too.
- **Six themes**, light and dark.

<p align="center">
  <img src="docs/screenshots/board.png" alt="A board of deals" width="440">
  <img src="docs/screenshots/mac.png" alt="The Mac app" width="440">
</p>

Accounts, permissions and comments are kept in a database on the server, not in your files.

## Privacy

- No telemetry. Your pages stay in your folder or on your server, unless you turn on Git sync with a repository you choose.
- There is one anonymous update check a day. Turn it off in **Settings → Updates**, or [on the server](docs/updates.md) with `CONCEPT_NO_UPDATE_CHECK=1`.
- [PRIVACY.md](PRIVACY.md) has the details, including how to remove everything.

## More

[File format](docs/SPEC.md) · [API](docs/API.md) · [Updates](docs/updates.md) · [Build from source](docs/guide.md#develop) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE). Concept is part of [Pareto Cybernetics](https://paretocybernetics.com/projects/concept/).
