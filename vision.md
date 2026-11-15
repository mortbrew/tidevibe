# Vision
## Purpose
A self-hosted Chrome and Edge sync server (a fork of loyalpartner/selfsync) so bookmarks, passwords, settings, history, tabs and extensions stay on your hardware, plus a planned companion workspaces extension.
## In scope
The Rust/Docker/SQLite selfsync server; Milestone 1 — run it in Docker, test Edge and Chrome tab and tab-group sync, then a bare save/restore workspaces MV3 extension; workspaces as windows, tabs, groups and pins with one window each; toolbar popup with keyboard/vim-first controls and a fuzzy switcher; shipping as a Docker image, Linux binaries, AUR, and `cargo install`.
## Out of scope
Storing sync data in a Google or Microsoft account; browsers beyond Chrome and Edge for now; deciding multi-user (explicitly later); exposing the unauthenticated sync port to the public internet.
## Design principles and non-negotiables
Fully self-hosted behind a reverse proxy. The extension signs in the way Bitwarden signs in to Vaultwarden. Free, with tips only. Upstream selfsync has no sync-port login; the admin port stays separate and must not be exposed the same way. The repo is public and auditable. Git is `dev`-only, one `dev`→`main` PR at a time, and no push or merge to `main` without Toby's OK. Where a user-facing UI exists, share vibekit theming and style, use `Q` as the only quit key (lowercase `q` never quits), and keep shared keys `Q`, Esc and `?`.
## Bots may decide alone
Milestone 1 server/Docker bring-up, documented sync testing, and implementation of the already-decided workspace model and popup UI; docs and tests that do not change the auth or data model.
## Captain decision hold (needs Toby)
Behavior changes, new dependencies, and anything security- or data-related, including passwords, sync protocol/auth, device approval, and admin-port exposure. Multi-user, license changes, paid features, and any push or merge to `main`.
