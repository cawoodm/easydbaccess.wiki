# Getting Started

easyDBAccess is a small database that lives entirely in your browser — no
server, no signup, no spreadsheet software. Open it, drop in a file, and you
have a working table you can sort, filter, edit, and export.

> Try it now: <https://cawoodm.github.io/easydbaccess/>

![Overview](./screenshots/overview.png)

## Where your data lives

| Where it runs | Where your data lives |
|---|---|
| Browser tab | Your browser's own private storage by default — a real SQLite database, kept on your device. Nothing leaves it unless you turn on sync. |
| Browser tab, in a file | A real SQLite `.edb` file you choose and save yourself — see [Database Files](Database-Files). Opt in per workspace. |
| Desktop app (Electron) | One real SQLite `.db` file on your disk, which you can open, save elsewhere and back up like any other file — see [Database Files](Database-Files). |

Creating a workspace in a browser asks which of the first two you want:

- **Simple** keeps it in the browser. Nothing to save, nothing to lose track of.
- **Advanced** puts it in a `.edb` file you can copy, back up and open in other
  SQLite tools. You press **Save**, or turn on autosave.

You can change your mind later: press **Save** on a browser workspace and it goes
into a file from then on.

Because everything is local by default, easyDBAccess works fully offline and
needs no account.

## Your first table

The fastest way to start is to drag a CSV or JSON file onto the browser
window — see [Importing Data](Importing-Data). You can also click **+ New
Table** in the header to define columns by hand.

Each table opens in its own window that you can drag, resize, minimize, and
maximize like a normal desktop window — see
[Tables and Windows](Tables-And-Windows).

## What to read next

- Dropped in a file? See [Importing Data](Importing-Data).
- Want to arrange your workspace? See
  [Tables and Windows](Tables-And-Windows).
- Want to sort or narrow down rows? See
  [Sorting, Filtering & Search](Sorting-Filtering-Search).
- Ready to back up or move to another device? See
  [Sharing & Sync](Sharing-And-Sync).
