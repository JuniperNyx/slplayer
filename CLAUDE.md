# slplayer

Web player for a Second Life multiscreen video system: one video controller plus
drop-in screen receivers. The page is hosted on GitHub Pages and plays through
parcel media, using a single parcel media URL.

## Rules

- **The VidList in the video controller is the only home for video config.** Don't
  add video lists, IDs, titles or per-video settings to this repo. The player
  only acts on what the URL tells it.
- There is one parcel media URL, so every screen loads the same address. Don't
  design features that need a different URL per screen.
- The controller and receiver scripts are not in this repo. The URL format below
  is the contract with them: changing a parameter's name or meaning also needs a
  controller change.

## Files

- `player.html`: the whole player. Plain HTML/CSS/JS, no build step, dependencies
  or tests.
- `aphi.webm`: a video file for direct playback via `?u=`. The code doesn't
  reference it.

## URL contract

| Part | Meaning |
|---|---|
| `?v=ID` | YouTube video |
| `?d=ID` | Google Drive file, shared as "Anyone with the link" |
| `?u=https://...` | Direct video file; anything not `https://` is ignored |
| `&t0=SECONDS` | Shared start time, Unix seconds, decimals allowed. Without it the video plays unsynced |
| `&mute=1` | Start muted |
| `&debug=1` | On-screen target time, drift, lag, seeks, state and clock skew (needs `t0`) |
| `#stop=SECONDS` | Shared stop time, Unix seconds |
| `?test=1` | Multiscreen template test card |
| `?test=codecs` | List of formats this viewer's browser can play |

If several sources are given, `u` wins, then `d`, then `v`.

## How it works

1. **Clock check.** Reads the web server's `Date` header and corrects the local
   clock only if it is more than 3 s off. Smaller differences are ignored on
   purpose, so screens on the same PC share the same clock.
2. **Load.** YouTube uses the IFrame API; Drive and direct files use a `<video>`
   element. Drive tries the Drive API first (`DRIVE_API_KEY`), then two download
   URLs. If every address fails, a message is shown.
3. **Adapters.** `youtubeAdapter` and `videoAdapter` expose the same methods, and
   the active one is `P`. Sync code only talks to `P`, so a new method must be
   added to both.
4. **Start.** If loaded before `t0`, the player waits for it. YouTube is first
   "primed": played muted briefly to buffer, then paused at 0.
5. **Sync.** The target position is always `now - t0`, so late arrivals join at
   the right place. `sync()` runs every 250 ms for 6 s after a seek, otherwise
   every second:
   - off by more than 0.3 s: seek, aiming ahead by a learned delay (`lag`)
   - off by more than 0.04 s: briefly change playback speed
6. **End.** Once `now - t0` passes the video's length, the screen goes black.
   There is no looping.

### Stopping

- Changing only the `#` part doesn't reload the page, so adding `#stop=` to the
  current URL lets every screen go black at the same moment.
- If the page *loads* with `#stop=` already present, nothing plays, **even if the
  stop time is in the future**. This is deliberate: it covers reloads during a
  stop and people arriving afterwards. So don't put a scheduled stop in the
  initial URL.
- Stopping is final for that page load (`ended` is never reset). Playing again
  needs a new page load without `#stop=`.

### Screen template

The test card defines the regions, as percentages of a square page: `sideL` and
`sideR` on top, `wide` in the middle (about 21.8% to 78.1%, where a 16:9 video
sits), and `ledL`, `led`, `ledR` along the bottom. The `#msg` box is inset to
match `wide`. Keep these numbers in step with the in-world screens.

## Things to know

- `DRIVE_API_KEY` is visible to anyone, as this is a client-side page. It must stay
  restricted to this website and the Drive API in Google Cloud.
- Playback happens in the Second Life viewer's built-in browser, so format support
  can differ from desktop browsers. Check with `?test=codecs`; the code comments
  say WebM works best.
- If autoplay with sound is refused, `<video>` playback falls back to muted.
  YouTube has no such fallback.
- To test, open the page with `&debug=1` and a recent `t0`, then check in-world.
  Pushing to the Pages branch changes the live player.
