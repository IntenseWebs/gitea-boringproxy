# gitea-boringproxy

Setup files for Gitea and [boringproxy](https://boringproxy.io/).

## What's here

- `gitea-upgrade.txt` — notes for stopping Gitea, replacing the binary, and starting it again with an `app.ini`.
- `iweb/` — a Gitea `app.ini`, systemd service files for Gitea and boringproxy, and a boringproxy database file.
- `nukvm/` — the same kind of files for a second deployment.

These are working copies of service configuration. Review them before using them, and do not treat published configuration as a place to keep secrets.

## License

The repository includes [GNU General Public License version 3](LICENSE) (`LICENSE` and `COPYING`).
