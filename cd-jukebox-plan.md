# CD Jukebox Plan

Replace the MP3 player's dropdown with a dial of CDs. You drag the dial until the CD
you want sits at the top, then click it: the CD slides up into the jukebox slot, starts
spinning, and the track plays.

Written 2026-10-22. Status: proposed, nothing implemented yet.

---

## 1. Reference

**Caveat:** the CD gallery artifact used as inspiration has not been seen yet. It isn't
in the artifact list (it may be shared from another org), and no link came with the
request. Everything below comes from the description: "drag until the CD I want appears
at the top, then click inserts it into the jukebox and plays."

That description fits two layouts:

- **Dial (chosen default):** CDs sit on a ring like a rotary CD changer. Dragging turns
  the ring, and 12 o'clock is the selected slot. Only the top arc shows in the panel,
  so it stays compact.
- **Vertical stack / coverflow:** CDs in a column, and the one at the top edge is
  selected. This is easier to build but less of a "thing".

### Reconcile with the reference (to do once the link is shared)

- [ ] Ring, stack, or coverflow? Flat or tilted in 3D?
- [ ] Drag feel: does it coast after release and snap to a slot?
- [ ] What the CDs look like (sheen, label art, hole, shadow)
- [ ] Hover and selection states
- [ ] Anything that happens on click that we should borrow for the insert animation

Update §3 and the decisions table from what the reference shows.

---

## 2. What exists today

- `shared/mp3player.js` is one 430-line closure. It builds the panel HTML, owns the
  `Audio` element, has prev/play/next/shuffle, volume, a custom dropdown playlist,
  minimize, Ctrl/Cmd shortcuts, and `localStorage` persistence under `mp3player_state`.
- `initializeMP3Player()` is called on 10 pages (`index`, `projects`, `blog`, five blog
  posts, and `projects/pathfinding|life`). `projects/melody.html` turns the
  player off in `config.js` and is unaffected.
- `shared/init.js` loads scripts in a fixed chain (config → navbar → Three.js →
  background → mp3player), then fires `sharedComponentsReady`.
- Playlist: 6 tracks in `audio/` (4–10 MB each), listed in `SiteConfig.mp3Player`.
  There's no cover art.
- Per-track colors already exist, but only in dead CSS: the
  `.mp3-playlist-select option[value=N]` rules in `style.css` style a `<select>` that
  is no longer rendered. `mp3PlayerConfig.position` is also unused.
- Layout: a fixed panel at bottom-left (`z-index: 15`) with the effects panel at
  bottom-right. On `portfolio-page` it starts minimized at ≤1100px.
- This is a multi-page site, so each navigation reloads the player, and it resumes
  from the saved `currentTime`. The jukebox keeps that behavior. Playback across page
  changes will still not be gapless.

### Existing bugs the revamp fixes

- **Restore claims to be playing when it isn't.** On page load, if the last state was
  playing, a `setTimeout` calls `togglePlay()`. The browser's autoplay policy rejects
  `play()`, but `isPlaying` is already `true` and the button shows ⏸ while nothing
  plays.
- `dropdown.value = currentTrack` sets a property on a `<div>`, which does nothing.
- If the selected track is missing, the `error` handler calls `nextTrack()`, which can
  loop forever when every file fails to load.

---

## 3. Architecture

### Rendering: DOM + CSS transforms

Each CD is a `<button>` positioned on a ring inside one wheel container. During a drag,
each frame writes one `transform: rotate()` to the container. A `requestAnimationFrame`
loop runs only while dragging, coasting, or snapping, and stops when the wheel is at
rest. The spinning disc in the slot is a CSS animation, so the compositor handles it.

Three.js r128 is already loaded, but a second WebGL context next to the 5000-particle
background costs more than this effect needs. DOM buttons also give keyboard focus and
screen-reader support for free. Keep Three.js as an option only if the reference turns
out to be a lit 3D carousel.

No new dependencies. The site stays zero-build.

### Panel layout (expanded)

```
┌─ ♪ JUKEBOX ─────────────── − ┐
│ ┌──────── slot ────────┐     │   ← seated CD spins in a window here
│ │   ◐  analogBass       │     │   ← marquee title
│ └──────────────────────┘     │
│ ▬▬▬▬▬▬▬▬▬▬▬▬░░░░░░░░  1:42   │   ← progress (click to seek: phase 4)
│   ⏮   ▶   ⏭   🔀   🔊 ━━●━   │
│               ╭─╮            │
│          ╭─╮  │●│  ╭─╮       │   ← the top CD is selected, glows, and its title
│     ╭─╮  │●│  ╰─╯  │●│ ╭─╮   │     shows above the dial
│     │●│  ╰─╯ ▲     ╰─╯ │●│   │
└──────────── dial ────────────┘   ← lower half of the ring is clipped
```

The selected CD at 12 o'clock sits directly under the slot, so "insert" is a short move
straight up. Panel width is about 300px, up from 250px. Height is about 380px expanded.

### Minimized

A small pill with a spinning mini disc in the track's color, the truncated title, and
▶/⏸. This replaces the current header-only minimized state.

### Phones (≤600px)

Minimized is the default, the same as now. Expanding opens a full-width bottom sheet
with a larger dial (CD size scales with sheet width). The sheet closes on the − button
or a swipe down on its header.

### Modules

| File | Change |
|---|---|
| `shared/mp3player.js` | Rewrite in place. Inside, three factories: `createAudioEngine()` (owns `Audio`, state, persistence, fade, emits `trackchange` / `play` / `pause` / `time` / `error`), `createCdWheel()` (ring, drag, inertia, snap, tap detection, keyboard), `createJukebox()` (panel, slot, controls, insert/eject state machine). Keep the `initializeMP3Player` and `clearMP3PlayerState` globals, so none of the 12 call sites change. |
| `shared/config.js` | Playlist entries gain `color` (moved from the dead CSS) and optional `cover` and `subtitle`. Remove the unused `position`. |
| `style.css` | Replace the "MP3 Player specific" section with jukebox, slot, dial, and CD styles. Delete the dead `.mp3-playlist-select` rules. |
| `img/cds/` (optional, new) | Square cover images, if real art gets made later. |

Rewrite `mp3player.js` in place rather than adding files, so the `init.js` load chain
doesn't change.

### Persistence

Keep the `mp3player_state` key and its fields (`currentTrack`, `isPlaying`, `volume`,
`shuffle`, `currentTime`) so returning visitors keep their track and volume. On load,
the dial turns to the saved track with no animation, and that CD shows already seated
in the slot.

---

## 4. Interaction spec

### Dial geometry

- `N` = playlist length, `step = 360 / N` (60° for 6 tracks).
- CD `i` sits at angle `i * step + θ`, where `θ` is the wheel rotation and 0° is
  12 o'clock.
- Selected index = `mod(round(-θ / step), N)`.
- With 6 CDs, the visible top arc shows about 5 of them. If the playlist grows past
  about 10, shrink the CDs or show only the nearest 7 to keep them from overlapping.

### Drag

- `pointerdown` on the dial: `setPointerCapture`. Record the pointer angle around the
  wheel center with `atan2(dx, -dy)`, so it feels like turning a knob.
- `pointermove`: wrap the angle delta into ±180° and add it to `θ`. Keep the last
  ~80 ms of samples for velocity.
- `pointerup`: project where the wheel would come to rest (`θ + v * k`), round that to
  the nearest slot, and ease there with a damped spring. Flicks coast across several
  CDs. Slow releases settle on the closest one.
- Set `touch-action: none` on the dial so dragging on a phone doesn't scroll the page.
- While the pointer is over the dial, the vertical mouse wheel steps one CD per notch
  (debounced). It's never intercepted anywhere else.
- When the selected CD changes during a drag, play a short tick (optional, muted by
  default, phase 4).

### Tap vs drag

A tap is under 6 px of movement and under 250 ms.

- Tap the **top** CD: insert it and play.
- Tap **any other** CD: turn the dial the shortest way until that CD is on top. A second
  tap inserts it.
- Tap the CD that's already seated: toggle play/pause.

### Autoplay policy (the detail that breaks on iOS if done wrong)

Call `audio.play()` **synchronously inside the tap handler**, not after the insert
animation finishes. iOS Safari and Chrome only allow playback from inside the user
gesture. Start with volume at 0 and fade to the saved volume over the ~600 ms insert,
so sound and motion arrive together.

If `play()` rejects (on restore, or when the first track fails), show the paused state
and a blinking `PRESS ▶` hint in VT323, using the existing `blink` keyframes. Never
show ⏸ before `play()` resolves.

### Insert / eject state machine

```
idle ──tap top CD──▶ ejecting (if a CD is seated) ──▶ inserting ──▶ seated
                         │ old CD drops back into          │ new CD rises into slot,
                         │ its empty dial position         │ clipped by the slot mask
```

- When a CD is inserted, it leaves its dial position and the wheel shows a faint empty
  "socket" ring there. On eject, it goes back to that spot.
- Animation: measure the CD's rect, move it to an overlay layer, then transition
  `transform` up into the slot (FLIP). The slot has `overflow: hidden`, so the CD looks
  swallowed. About 400 ms eject and 600 ms insert.
- Prev, next, shuffle, and `ended` go through the same machine: eject, turn the dial to
  the new CD, insert. If the panel is minimized or `prefers-reduced-motion` is set, the
  swap is instant.
- Taps that arrive mid-animation are queued (only the last one is kept), not dropped,
  and never run in parallel.

### Seated disc

The CD shows through a round window in the slot and rotates with a CSS animation. Its
`animation-play-state` follows play/pause, so pausing freezes the disc mid-spin.

### Keyboard and accessibility

- The dial is one focusable element with `role="listbox"`. Each CD is a
  `role="option"` with `aria-label="<title>"`, and `aria-activedescendant` tracks the
  top CD.
- ←/→ turn the dial one CD. Enter or Space inserts or toggles. Home/End jump to the
  first or last track.
- A polite `aria-live` region announces "Now playing: <title>".
- Keep the existing global Ctrl/Cmd+Space / ←/→ shortcuts.

### Reduced motion

No coasting (snap straight to the slot), no disc spin, and insert/eject become a
150 ms cross-fade.

---

## 5. CD look (retro adaptation)

Each CD is a circle built from layers:

1. **Label art:** `cover` image if set. Otherwise a generated face: a radial gradient
   in the track's `color`, the title in Press Start 2P curved along the rim (SVG
   `textPath`) or set straight in VT323.
2. **Iridescent sheen:** a `conic-gradient` of translucent magenta, cyan, and yellow
   (the site's palette) with `mix-blend-mode: screen`. The sheen is counter-rotated
   against `θ` so the light appears fixed while the disc turns.
3. **Center hole:** a `mask: radial-gradient(...)` cut, so the background shows
   through.
4. **Selected state:** the top CD scales up to 1.1 and gets a neon `box-shadow` in its
   track color. Its title appears above the dial, flickering in with the existing
   `.glitch-effect`.

Starting track colors, taken from the dead CSS:

| Track | Color |
|---|---|
| analogBass | `#ff6b6b` |
| artificialGlass | `#00ffff` |
| frostbittenFeet | `#87ceeb` |
| minecraftDeathcore | `#32cd32` |
| slofi | `#ff69b4` |
| waveMobbin | `#9370db` |

---

## 6. Phases (each shippable on its own)

1. **Engine split, no visual change.** Pull the audio engine out of the UI closure
   behind events. Fix the restore bug (`isPlaying` only becomes true when `play()`
   resolves), the `dropdown.value` no-op, and the endless error loop. Move track colors
   into `config.js`. The dropdown still works.
2. **Dial + jukebox.** New panel layout, CD ring with drag and snap, tap to rotate and
   tap to insert, synchronous play in the tap handler, keyboard support and ARIA. The
   dropdown is removed. The CD seats instantly, with no animation yet.
3. **Motion.** Inertia coasting, the insert/eject state machine and FLIP animation,
   volume fade-in, spinning seated disc, prev/next/ended routed through the machine.
4. **Polish.** Generated CD faces with sheen and rim text, minimized pill, phone bottom
   sheet, reduced-motion path, click-to-seek progress, optional dial tick sound,
   optional `AnalyserNode` light bar in the slot. Reconcile with the reference artifact.

Test each phase on 3 setups: Chrome desktop, Safari desktop, and iOS Safari (for the
autoplay and pointer-capture behavior).

---

## 7. Decisions (defaults apply unless changed)

| Decision | Default | Alternative |
|---|---|---|
| Geometry | Rotary dial, top arc visible, 12 o'clock selected | Vertical stack or coverflow if the reference shows one |
| Where the dial lives | Inside the expanded player panel | A separate full-screen "jukebox" overlay opened from a compact player |
| Rendering | DOM + CSS transforms | Three.js, only for a lit 3D carousel |
| CD art | Generated faces from track colors | Real square covers in `img/cds/` |
| Tap on a non-top CD | Turns it to the top; a second tap inserts | Turns it and inserts in one tap |
| Track change from ⏭ / ended | Animated eject, turn, insert (instant when minimized) | Always instant |
| Phones | Minimized pill; expanding opens a bottom sheet | Dial hidden on phones, plain list instead |

If the front-page Works slider (`works-slider-plan.md`) is also built, both need the
same drag-with-inertia logic. Build it here first, then move it into a small shared
helper when the slider starts.
