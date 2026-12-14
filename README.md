# Living Earth · Little Wonders

A gentle 3D nature game for children. Walk a low-poly park, help sixteen places (plant milkweed, follow pawprints, test pond water, restore a garden, wetland, desert wash and sea-ice edge), and earn a doll and a collector card for each one. Cards cite real sources; the activities are simplified models, not claims that a player undoes real harm.

## Play

This is the public play copy, served by GitHub Pages. To run it locally, serve the folder with any static web server (ES modules do not load from `file://`) and open `index.html`. There is no build step, no login, no tracking and no network use at run time. Three.js r158 is vendored in `vendor/` under its MIT license.

## Saves

Progress stays in this browser's localStorage under `living-earth-regions-v5`. Older keys (`-tools-v4`, `-collection-v3`, `-diorama-v2`, `-field-notes-v1`) are only read for migration and never written. Other keys: `-previous` (the save before the last restore), `-corrupt` (a copy of an unreadable save, kept before a fresh start) and `living-earth-last-export`. Settings can export and restore a JSON backup.

## Version

The visible version is in Settings ("3D playtest"). First-party files carry a matching `?v=` so returning players get new code.
