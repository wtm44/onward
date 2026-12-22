# Onward

A very simple kanban board, with lists and notes on the side.

**Live:** https://wtm44.github.io/onward/

## What it does

- Four columns to start (Need to do, Doing today, Waiting, Done); add, rename, move or delete them
- Tap to finish, drag to move, one tap to delete, with undo and 7 days to restore
- Due dates that turn red when late
- Lists with headers (for example, by store) and plain notes

## How it's built

One HTML file with plain JavaScript and CSS. No build step and no libraries.

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Name and icons for "Add to Home Screen" |
| `icon-180.png`, `icon-512.png` | App icons |

To run it locally, serve the folder (`python3 -m http.server`) and open http://localhost:8000.

## Status

Test version: tasks are saved in the browser you use, and don't sync between devices yet. Accounts and sync are next, using Supabase.

Storage sits in one function, `openStore()`, so the backend can change without touching the rest.

**Never commit the Supabase secret key.** Only the publishable key belongs in this repo.
