# Savegames

Clean save files (no cheats used) for the 1.0 PC version of the game, listed in
MacAndreas's Savegames tab. The app reads `index.json` from the `main` branch,
shows each save with a Download button, and once downloaded gives it a switch:
on puts it in a free slot of the game's load list (eight at most), off takes it
out again.

Every save here is checked before it is added: the game's own count of cheats
used, stored in the save, must be zero. The app checks it again after the
download.

## index.json

| Field | Needed | What it is |
| --- | --- | --- |
| `id` | yes | The name the app keeps the file under: small letters, digits and dashes, 40 at most, never reused. |
| `name` | yes | Shown as the row's name and found by the search. |
| `file` | yes | The save, beside `index.json` (`saves/<id>.b`) or a full `https://` address. |
| `save_version` | yes | The version id inside the save (its bytes 5 to 8, as a hex number). |
| `completion` | no | How much is completed, 0 to 100. |
| `about`, `author`, `date` | no | One short line; who made it; when it was added. |
| `size`, `sha256` | no | Checked after the download; a file that differs is refused. |

## Adding a save

Open a pull request with the file in `saves/` and its entry in `index.json`.
Saves with cheats used, or from another version of the game, are not accepted.
