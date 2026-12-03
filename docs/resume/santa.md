# Saint Scernding: where things stand (resume note)

For the next agent or person picking this up. No participant details here, and none ever go in this repo.

## The 2026 event
- Sign-ups are closed and names were drawn on 2026-10-28. Every draw DM was delivered, and the bot is in the
  `drawn` phase. Gift night comes later in December; the date and venue are in the bot's settings
  (`/santa-admin status`).
- The bot runs by itself until then: milestone countdown posts, any scheduled reminders, and `/guess`
  (locked on gift night).

## Left to do before it ends
1. Gift night happens in person. The bot never decides the hand-out order.
2. After gift night the organizer runs `/santa-admin wrap-up`. It posts the recap and guess results, saves the year
   to `/hall-of-fame` (so pairings don't repeat next year), and moves the phase to `revealed`.
3. Next year: `/santa-admin new-season`.

## Status on 2026-12-02 (handover into the app's own pod)
- The bot is healthy on kraken (container `santa-bot-1`, 0 restarts), deployed at `705a0d0` (#3). `main` is at
  `255f660` (#4), which only adds this note, `docs/trailer-brief.md` and `assets/santa-letter.png` to the repo, so
  nothing on `main` is waiting to be deployed.
- No open PRs, no work in progress. The branches `docs/keep-local-files` and `krasnodar/pin-and-lockdown` are
  already squash-merged (#4, #3) and can be deleted.
- On Erik's instruction the project moved into its own Krasnodar pod `santa` (2026-12-02/03). Its data moved onto
  the pod's lease volume on 2026-12-03 (11 s, every file hash-checked, bot healthy afterwards on `705a0d0`). The
  path the app uses did not change (see below).
- Next steps: none until gift night. Then `/santa-admin wrap-up` (organizer). No code changes planned.

## Traps
- Never run `bot.py` (or `start.bat` / `supervisor.py`) from a checkout: one token, one copy, and kraken runs it.
  Two copies give double replies. Tests (`pytest`) are safe; they never connect.
- Never open or print `santa.db`; it holds the secret draw.
- Ship as PR → merge → deploy, never by hand.
- The repo is public: no participant names, server IDs or secrets in commits, PRs or docs.
- `connected` in the heartbeat follows gateway events (`on_connect`/`on_disconnect`/`on_resumed`), not
  `is_ready()`, which discord.py never clears on reconnect. The container health check relies on that.

## Where it runs and where the data lives
- Production is the Krasnodar app `santa` on the server `kraken` (since 2026-11-07). Check it with
  `krasnodar status santa` and `krasnodar logs santa`. Ship changes as PR → merge → deploy (from the pod: the `app_deploy` tool; on kraken: `sudo krasnodar deploy santa`).
- The live data is `/srv/data/santa/state` on kraken (root-only path, mounted at `/data` in the container). Since
  2026-12-03 that path is a mount of the santa pod's lease volume (physically `/srv/data/.leases/santa/santa/state`). It holds
  `santa.db`, `logs/`, `backup/santa.db` (the backup hook's copy) and `assets/santa-letter.png`. Krasnodar takes a
  nightly restic backup.
- One bot token means one running copy. Never start a second bot anywhere while kraken runs it.
- `santa.db` holds the secret draw. Never open it or print it. Look at it only through scripts that print counts or
  results, never names.

## The old Windows set-up is gone
The bot first ran on Erik's Windows PC: `start.bat`, `install_autostart.ps1` (a scheduled task) and `supervisor.py`
kept it alive, with `santa.db` and `logs/` in the checkout. That task was disabled at the move, and the PC itself
moves to Ubuntu in late November 2026, so that set-up no longer exists. The scripts stay in the repo for anyone
self-hosting on Windows. Local development now means `docker compose` with `deploy/dev.env.example` and a fake
token. `assets/santa-letter.png` is in the repo; copy it into the data folder's `assets/` for the letter picture.
