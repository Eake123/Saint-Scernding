# Brief: make the Saint Scernding trailer GIF

You're making a looping GIF trailer for the top of `README.md` in this repo
(`D:\Secret-Santa`, GitHub: https://github.com/Eake123/Saint-Scernding). Saint Scernding is an open-source
Secret Santa Discord bot. Read `README.md` and `santa/intro.py` first to get the features and the tone
(loud, cringe, emoji-heavy, a little edgy).

## Target
- **~18 seconds**, loops forever, **800×450**, **15 fps**, **under 8 MB** (GitHub shows GIFs up to 10 MB)
- Output: `docs/trailer.gif`, then add `![Saint Scernding trailer](docs/trailer.gif)` right under the README title

## Method: animate a fake Discord in HTML, capture it frame by frame
Don't screen-record real Discord. That would expose real usernames and server IDs, needs several accounts to
show the anonymous messaging, and comes out jittery. Build it instead:

1. **`docs/trailer/index.html`**: one self-contained page that looks like Discord's dark theme, 800×450.
   Drive every animation from a single JS function `window.render(t)` (t = seconds) that sets the whole
   scene for that exact moment. No CSS transitions or `setTimeout`s. That keeps every frame deterministic.
2. **`docs/trailer/render.py`**: Playwright (`pip install playwright` then `playwright install chromium`).
   For each frame `i` in `range(18 * 15)`, call `page.evaluate(f"render({i/15})")` and screenshot the
   800×450 viewport to `frames/0000.png`…
3. **Assemble with ffmpeg** (already installed on this machine):
   ```bash
   ffmpeg -y -framerate 15 -i frames/%04d.png -vf "palettegen=stats_mode=diff:max_colors=128" palette.png
   ffmpeg -y -framerate 15 -i frames/%04d.png -i palette.png -lavfi "paletteuse=dither=bayer:bayer_scale=5:diff_mode=rectangle" -loop 0 ../trailer.gif
   ```
   If it's over 8 MB, drop to 12 fps or 96 colours before shrinking the size.
4. **Check your work:** open a handful of frames (one per scene) with your Read tool and look at them.
   Fix anything clipped, overlapping, or unreadable before building the final GIF.

## Look (match Discord + the bot)
- Discord: background `#313338`, channel sidebar `#2b2d31`, text `#dbdee1`, muted `#949ba4`,
  embeds `#2b2d31` with a 4px coloured left bar. Buttons: blurple `#5865f2`, green `#248046`, grey `#4e5058`
- Bot embed colours (from `santa/ui.py`): red `rgb(196,30,58)`, green `rgb(22,125,74)`, gold `rgb(212,160,23)`
- Emoji: load Twemoji from `cdn.jsdelivr.net` so the emoji look like Discord's
- **Use the real text.** Copy titles, button labels and messages from `santa/intro.py`, `santa/ui.py`
  (`BUTTONS`) and `santa/actions.py` rather than inventing new copy
- **Fake people only:** use reindeer usernames (Dasher, Vixen, Blitzen, Comet, Cupid…), never real members.
  The venue is "The Last Straw", the budget is $100

## Storyboard (≈18s)
| Time | Scene |
|---|---|
| 0–2.5s | Title card: 🎅 **Saint Scernding**, "the open-source Secret Santa bot for Discord" |
| 2.5–5.5s | `#secret-santa`: the intro embed "🎅🎄✨ HO HO HOLY SH*T IT'S SECRET SANTA SZN" slides in. A cursor clicks **🎁 Join**, the ephemeral "🎁 You're in!" pops, and the panel counter ticks from 1 to 23 |
| 5.5–8s | 📝 Wishlist modal: text types into "What would you love to get?" |
| 8–11s | Organizer runs `/santa-admin draw` → **🎲 Draw names!** → a DM slides in: "🎅 You're the Secret Santa for… Vixen!" |
| 11–14s | Anonymous DMs: "🎅 A message from your Secret Santa: what's your hoodie size? 👀", then Vixen's **↩️ Reply** answer |
| 14–16s | Countdown post: "🎄 **3 days** until gift night at The Last Straw!" and a **🎁 I've got my gift** click |
| 16–18s | End card: ⭐ **Open source · MIT** · `github.com/Eake123/Saint-Scernding`, then a clean cut back to frame 1 for the loop |

## Don'ts
- Don't change the bot's code, and never read or commit `.env` or `santa.db`
- Don't use screenshots of the real Discord server
- Keep `frames/` and `palette.png` out of git (add them to `.gitignore`). Commit only `index.html`, `render.py` and the final GIF
