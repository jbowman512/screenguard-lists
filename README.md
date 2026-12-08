# screenguard-lists

Data files for the [ScreenGuard](https://github.com/jbowman512/ScreenGuard)
Content Filter. These are the two large blocklist databases that ScreenGuard
fetches at build time (`tools/fetch_lists.sh` in the main repo), which verifies
each file's SHA-256 against `CHECKSUMS` before use. A checksum mismatch aborts
the build.

## Files

| File           | Contents                            | Entries |
| -------------- | ----------------------------------- | ------- |
| `domains.db`   | Domain blocklist (SQLite)           | 953,176 |
| `pornstars.db` | Performer-name blocklist (SQLite)   | 162,436 |
| `CHECKSUMS`    | SHA-256 manifest for the two databases | —     |

## Sources and attribution

- **`domains.db`** — Derived from the **Block List Project** `porn.txt`
  ([github.com/blocklistproject/Lists](https://github.com/blocklistproject/Lists),
  now archived). That project is licensed under
  [The Unlicense](https://unlicense.org) (public domain).
  Raw source: <https://raw.githubusercontent.com/blocklistproject/Lists/main/porn.txt>

- **`pornstars.db`** — Derived from **Babepedia**
  ([babepedia.com](https://www.babepedia.com)) performer names, combined with a
  small local seed list.

## License

The `domains.db` data is derived from The Block List Project, which is released
under The Unlicense. The database files are provided as-is, without warranty of
any kind, for use with ScreenGuard.

## Updating

Rebuild the databases from their source lists, regenerate `CHECKSUMS`, and push
a commit. ScreenGuard picks up the new files on its next build (checksum-verified).
