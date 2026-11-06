# Developer Guide

## Running from source

You need [Node.js](https://nodejs.org) 22 or newer.

```bat
install.bat
run.bat
```

| Command | What it does |
| --- | --- |
| `run.bat dev` | Start with hot reload |
| `npm test` | Run the tests |
| `npm run typecheck` | Check the types |
| `npm run build:win` | Build the installer `.exe` into `dist` |

The installer is built with Electron, electron-vite, React, Tailwind and TypeScript.

## Repo layout

| Path | Holds |
| --- | --- |
| `addons/` | One folder for each addon |
| `catalog/addons.json` | The name, description and features shown in the installer |
| `catalog/icons/` | One square icon for each addon |
| `src/main/` | Finding the game, and installing and uninstalling addons |
| `src/renderer/` | The installer's interface |
| `tests/` | Installer tests |

## Adding an addon

1. Put the addon's folder in `addons/`, named the same as its `.toc` file. Its `## Version:` line sets the version shown in the installer.
2. Add an entry to `catalog/addons.json`. Its `id` is the folder name.
3. Add a square PNG icon at `catalog/icons/<id>.png`.

## Updating an addon

Raise the `## Version:` line in the addon's `.toc` file whenever it changes, or the installer won't offer **Update**.

## Releases

Every push to `main` runs the type checks and tests, builds the installer, and publishes a release with the `.exe` attached. If a check fails, nothing is released. Don't create tags by hand.

The release uses the version in `package.json`. If that version already has a release, it uses the next patch version instead. Raise `package.json` only for a bigger jump.

The installer's version and the addons' versions are separate. For example, installer v1.0.1 contains Level Up Tracker 1.2.0.

## License

MIT, except the RulZ name and logo. See [LOGO-NOTICE.md](https://github.com/speedyrulz/RulZ-WoW-Forever-Addons/blob/main/LOGO-NOTICE.md).
