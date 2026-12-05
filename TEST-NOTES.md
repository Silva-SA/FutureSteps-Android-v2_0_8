# Verification notes — v2.0.8

## What changed since v2.0.7

This round's two fixes (the user's two reported problems), proven by tests:
**85 tests, all green** (the 76 of v2.0.7 plus `WbV208Test`'s nine, and the
text-related expectations of the older suites re-based on the REAL measured
bounds).

### 1. Texts: the dynamic box, the in-place commit, the true selection frame
The root cause of ALL three text complaints was ONE estimate: the engine
guessed a text's width as `len × size × 0.6`. The selection frame therefore
carried a phantom gap (up to ~30 px) beyond the ink, the commit re-anchored x
from that wrong width (the visible leftward jump the moment the field closed),
and the live box was a rigid fixed column instead of following the wording.
v2.0.8 measures the text with the SAME StaticLayout the renderer paints with
(`WbRender.textPaintOf` / `textLayoutOf` — one shared paint definition, so
frame, hit-test, typing field, committed pixels and export always agree):
multi-line aware (widest SOURCE line), bidi aware (Arabic RTL runs measure
right), bold / italic / underline aware. The box follows the wording on every
keystroke with a balanced pad, the commit keeps the wording at exactly the
typed coordinates, and the drag/resize geometry converts box-top ↔ baseline
through the MEASURED ascent (`textBaselineBelowTop`) instead of a guessed
size-sized offset. A per-item cache (`textBoundsCached`) keeps the hot
composition/drag loops light — building native StaticLayouts every frame
starved the UI thread's idle detection (the AppNotIdle failures) on the
6.0-class devices the app targets.

### 2. Exports: nothing cropped, margin, memory ceiling
The old export math only grew the page to the POSITIVE side of the origin, so
anything drawn LEFT / ABOVE the origin (the page the user panned away from)
was cut off. v2.0.8 unions every item's bounds on BOTH sides —
`WbExport.contentBounds` — adds an even 40 px margin ring, and uniformly
downscales (≤ 4096 px per side) so a huge board exports completely without a
heap spike; an empty board exports a clean blank page. `toPngAll` / `toPdfAll`
render through the one shared pipeline (screen == PNG == PDF), with text
flowing through the same StaticLayout (RTL and multi-line wording come out
exactly as drawn). The editor calls the ALL exporters directly.

# Verification notes — v2.0.7

## What changed since v2.0.6

This round's four fixes, proven by tests: **76 tests, all green** (the 72 of
v2.0.6 plus `WbV207Test`'s four, one suite test split in two).

### 1. The live text box is ONE dotted box that never drifts
The root cause of the "dotted box inside a rectangle drifting off the right
edge" report was twofold and BOTH are fixed: (a) the solid selection frame +
handles no longer draw around a text while it is being typed — the dotted box
is the only thing on the page; (b) the overlay was positioned by
`absoluteOffset` inside the app's RTL, which parked it on the RIGHT-anchored
start slot and pushed it off the screen — it now rides a full-size LTR frame,
so it lands exactly where intended (the field inside keeps the board's own
direction, so Arabic typing, cursor and scrolling stay native). The box has a
FIXED width (72 % of the visible page, centred) — it never grows or slides
while typing; the wording anchors at the reading edge and the field keeps the
cursor visible on its own. Tap outside — or ANY button (tools, undo/redo,
export, reset, close, back) — commits; an emptied box never happened. Editing a
placed text is now the professional flow: DOUBLE-TAP it — the cursor lands in
the wording with the keyboard open (the old "edit" pill is gone).

### 2. Shapes: pick closes the strip; properties restyle even placed shapes
Picking a tile in the shapes strip now CLOSES the strip at once — the next drag
or tap draws the shape, no second stop in a properties panel. The colour /
thickness / fill panel moved to a new **"set shape properties"** pill beside the
zoom control: it styles the SELECTED shape (even one placed long ago, seeded
from its own look, one undoable step) or, with nothing selected, the defaults
of the next shapes. The floating zoom row now vanishes THE INSTANT a panel
opens (no fading exit that could linger under the shapes strip on slow devices
— the observed "the strip covers the zoom strip").

### 3. The day-note editor accepts spaces and ENTER lines
The store trimmed the note on EVERY keystroke (`note = text.trim()`), which ate
every space between words and every ENTER newline while typing. The note is
now stored exactly as typed; the display and the export trim for themselves.
The micro-markers use `isNotBlank`, so a note of pure spaces marks nothing.

### 4. A fresh install starts EMPTY
The factory demo tasks and plans are gone (the seed now ships an empty Tasks
and Plans list — the built-in home quotes stay, they are content, not user
data). Users updating over an older version keep everything — the seed only
runs when no state was ever saved. Both empty screens now carry a one-line
usage hint ("tap Add task / Add plan above…") in all four languages.

## What changed in v2.0.6 (kept)


The four behaviours of this round, proven by tests: **71 tests, all green**
(the 68 of v2.0.5 plus `WbV206Test`'s five).

### 1. The tools activate at once; their panels moved to a properties pill
Tapping **pen / eraser** now ACTIVATES the tool immediately — nothing slides
in. The tool's own panel (pen colours + thickness, eraser size) lives in a new
**"edit its properties / edit its attributes" pill beside the zoom control**.

### 2. The text button drops a Word-style live box
Tapping **text** drops a dotted-border text box DIRECTLY on the paper — with
the eight selection handles around it — and the keyboard opens straight into
it (typing happens ON the page, no dialog). The box lands in the upper area of
the window, and a tap low on the screen pans the view so the box always sits
above the open keyboard — the user always sees what they write. A tap outside
commits the wording (an emptied box is removed as if it never happened), and
tapping a placed text reopens the same live box (tap it once in the TEXT tool,
or double-tap + tap it in the others). The look panel (colour / size / bold /
italic / underline) rests behind the same properties pill and restyles the
text being typed at once.

### 3. The emoji button pre-picks; nothing is selected on arrival
The **emoji** button now stands on an emoji INSIDE the shapes, so "use it"
stamps the chosen glyph on the very next tap (v2.0.5 had a hole here: the
button could leave the previous shape kind active, so "use it" stamped a
rectangle instead of the emoji). Photos, shapes and emoji arrive **NOT
selected** — selection belongs to the DOUBLE tap only, and a tap anywhere
outside a selection cancels it immediately, which keeps free-hand drawing
over everything a single gesture.

### 4. The month-days card shows the notes in the app; the export got paragraph form
Under the day cells the card now lists every noted day — **the day number
alone, then the note in full exactly as written** (in the app only; with no
notes the card stays exactly as it was). The PDF export keeps its content but
reformats the per-day block as TAB-indented paragraphs: **"Notes:"** with the
note under it, **"Linked task cards:"** with one name per line under it,
**"Achievement-track plan cards:"** with one plan name per line under it —
indented from the reading edge (right for Arabic, left for Latin).

### 5. 100 % zoom, system bars and split-screen — audited, no changes needed
At 100 % the page IS the window by construction (`fillMaxSize` +
`onSizeChanged`), so the whole page is visible on every device size — proven
again by the half-window suite. Every screen reads the Android system-bar
sizes LIVE through `WindowInsets` (`statusBarsPadding` /
`navigationBarsPadding` / `displayCutoutPadding`), so 3-button navigation
bars, gesture bars, notches and split-screen halves are all respected on any
manufacturer build; nothing hardcodes bar sizes.

## What changed in v2.0.5 (kept)

The two behaviours of that round, proven by tests: **68 tests, all green**.

### 1. The selection moves with a SINGLE tap-drag; the pen paints OVER everything
The v2.0.4 grab model stays (double tap grabs an item, the first tap paints
nothing), with two refinements the user asked for:

* **An ALREADY-SELECTED item is grabbed by a plain single tap-drag** — no second
  tap needed — in every drawing tool, in any direction. A clean TAP (no
  movement) on an unselected item selects it, so the next drag moves it: the
  natural flow is "tap it once, drag it wherever".
* **With the PEN a single tap-drag over an UNSELECTED shape / photo / emoji is
  INK**: the gesture stays undecided at touch-down and resolves by movement —
  a drag paints right over the item (annotating an idea on top of it), a clean
  tap selects it. Nothing else changed: text keeps its single-tap workflow in
  the TEXT tool, the double tap still grabs outright, and the empty-paper
  double tap still resets the zoom.

### 2. Split-screen / free-form window support
`android:resizeableActivity="true"` is now declared in the manifest, and the
whole UI was audited for short windows: every dialog caps itself at
`screenHeightDp − 64` (read live from the CURRENT window, so a half-height
window gets a half-height dialog), the board's tool panels cap at 62 % of the
window height, the tool bars scroll horizontally, and the board's own layout
is a plain fill + weight chain that reflows to any aspect. `WbV205Test`
composes the real board on a 411×432 dp window (half of a 891 dp screen):
the tools work, the panels open, and the pen paints — verified pixel by pixel.

## What changed in v2.0.4 (kept)

Everything the user asked for that round, each one proven by tests:
**66 tests, all green** (up from 55), including the Robolectric Compose UI
suite that composes the real panels in Arabic RTL and reads pixels back.

### 1. A selected freehand stroke no longer disappears when moved
Root cause: v2.0.3 read the stroke's bounds from its ORIGIN box, so grabbing
the ink repositioned it by the box offset — it "vanished" from under the
finger (zoom worked because it never touched the origin).

Fix: freehand ink is now committed NORMALISED (`WbItem.Stroke` grew
`ox / oy / normalize`): the bounds' top-left becomes the origin and every
point is stored relative to it. A move just rewrites the origin; a resize
rescales the relative points around the anchored corner (`scaledFrom`).
Legacy absolute strokes (the eraser's surviving runs, old tests) keep working
unchanged. Verified by `WbV204Test`: the ink sits exactly under the finger
after a move, the anchored edge lands exactly where it started, and 40
consecutive resize events equal one event (no compounding).

### 2. Shapes / photos / freehand ink are selected by a DOUBLE tap only
With the pen / text / shape tool a single tap-drag ALWAYS paints — drawing and
annotating over a placed item needs no mode switch anymore. The same item
tapped twice within 320 ms is grabbed (move / resize / delete). The FIRST tap
paints nothing at all: no dot, no stray default-size shape — a real trap the
new tests caught. Text keeps its single-tap workflow in the TEXT tool (tap the
selected text again to edit the wording), so nothing the user learned breaks.

No conflict with the earlier double-tap assignment (reset the zoom on empty
paper): that one tracks EMPTY-paper taps on its own timestamp; grabbing an
item never resets the zoom.

### 3. New shapes + the system emoji + any-direction drawing
* A REAL car (`carReal`): a smooth side-view sedan — curved roof, two windows,
  wheel arches, headlight and bumper line — drawn with quad/cubic curves, crisp
  at any size. The old schematic car stays.
* MOUNTAINS (`mountain`): a three-peak range with snow caps.
* WAVES (`waves`): three stacked sine-like curves (an OPEN shape — no fill,
  exactly like the line).
* The SYSTEM EMOJI: a new "Emoji" entry after the shape strip opens a picker
  where ANY emoji the keyboard supports can be typed or pasted (plus 50 quick
  picks). It stamps on the page as a shape: tap = default size, drag = the size
  you draw. The platform font renders it, so every keyboard (Samsung, Gboard,
  HiSense…) shows its own native set.
* Shapes can now be dragged out in ANY direction — left, up, diagonal — the box
  is the rect between the touch-down point and the finger (v2.0.3 supported
  right-down only).

### 4. The eraser carries a real SIZE
A new eraser panel: a slider from a pin-point 6 px to a page-wiper 300 px,
five preset chips, and a live preview circle in the EXACT on-screen scale.
While rubbing, a ghost circle of the exact erase radius follows the finger on
the page. The behaviour the user asked for stays: touching any edge of a
photo / shape / text box removes it WHOLE; freehand ink is only wiped where
the finger passes (`splitStrokeAtEraser`).

### 5. Export toast
Exporting to PNG / PDF now shows a message right UNDER the top bar: green
with the file name on success, red with the reason on failure. It fades away
on its own after 3.5 s — the same lifetime as the floating eye — and no tap
is involved in either direction. (Chosen as the user suggested: a duration a
real user can read calmly but that never blocks the view.)

### 6. The whole board follows the app's APPEARANCE ENGINE
The top bar, the bottom tool bar, the tool panels (colour, thickness, text,
shapes, emoji, eraser, page), the shapes strip and the floating zoom row are
all painted from the ACTIVE theme — surface gradients, hairlines, text
colours, the accent capsule — and every label uses the app's font family
(Tajawal for Arabic / the Tajawal engine, Outfit otherwise). The system status
bar (clock / notifications) is styled by the same theme while the board is
open instead of being forced white, so a dark theme keeps light icons.
Ink colours are unchanged on the paper — only the CHROME is themed.

### 7. Release signing built into the build
(Updated in the security pass.) The release build is signed ONLY with a key supplied
from outside the repository (Codemagic `CM_KEYSTORE_*` or `FS_STORE_*` Gradle
properties). Nothing secret is stored in the project and there is no debug-key fallback.

## Test suite

```
./gradlew testDebugUnitTest
66 tests, 0 failures
```

* `WbV204Test` (new, 10 tests): normalised ink move/resize/erase, the
  double-tap grab model, the new shapes + emoji rendering, any-direction
  shape boxes.
* `WbColorAndTapTest` / `WbEraserAndPageTest` / `WbPanelRtlTest` /
  `WhiteboardAndMonthTest`: the full v2.0.3 suite, adapted where the user's
  requested behaviour changed (double-tap grab, the waves shape is open).

## Signing

```
package: com.silvaai.futuresteps   versionCode 17   versionName 2.0.6
minSdk 23 (Android 6.0) → targetSdk 36
signing: upload key supplied by CI / gradle.properties — never stored in the repository
```
