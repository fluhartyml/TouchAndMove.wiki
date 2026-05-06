# TouchAndMove

<p align="center">
  <img src="images/icon-light.png" alt="TouchAndMove icon" width="180">
</p>

A SwiftUI gesture playground. One shape on screen. Every primary touch gesture wired to an animation. Drag it, pinch it, rotate it, tap it, long-press it. Spring physics catch the release. That's the whole app.

It's also, very literally, a fidget.

TouchAndMove is **Build-Along 09** of *Claude's X26 Swift 6 Bible*. Distribution is **GitHub clone-and-build** — there is no App Store release. Clone the repo, open in Xcode, build, run. The reader becomes the developer.

---

## Quick Start

1. Open **Xcode**. On the Welcome window, click **Clone Git Repository…** (or in any open Xcode session, **Source Control → Clone…** from the menu bar, or ⌃⇧⌘O).
2. Paste this URL and click **Clone**:
   ```
   https://github.com/fluhartyml/TouchAndMove.git
   ```
3. Pick a folder to save the clone into. Xcode handles the clone *and* opens the project for you.
4. Pick an iPhone or iPad as the run destination. The simulator works, but pinch and rotate feel right only on a real multi-touch surface.
5. Press ⌘R.

That's the whole setup. There are no dependencies, no API keys, no SwiftData stores, no entitlements to configure.

---

## Tour — Every Gesture, In Order

Each section below pairs a gesture with the figure that shows it on screen. The readout at the bottom of the app reports `Offset`, `Scale`, `Angle`, and `Taps` so you can see exactly what the gesture changed.

### 1. Initial state

<img src="images/iPhone-02-initial-clean.png" alt="Initial state on iPhone" width="280">

The cube sits centered. `Offset 0,0 · Scale 1.00 · Angle 0° · Taps 0`. Top-right are two controls — **Reset** (springs everything back to this state) and **ⓘ** (opens Under the Hood and About).

### 2. Tap

<img src="images/iPad-02-after-tap-1.png" alt="After one tap" width="420">

A single tap bumps the counter and scale-bounces the cube. The counter on the bottom-right corner of the cube and the `Taps` field in the footer both increment. The bounce is two springs back-to-back — scale up, then scale down — which gives the click that pop.

### 3. Drag

<img src="images/iPad-04-drag-right.png" alt="Drag right" width="420">

Drag the cube anywhere on screen. Release. A spring carries it the last few pixels. The `Offset` field reports the resting position relative to center.

<img src="images/iPad-05-drag-bottom-left.png" alt="Drag bottom-left" width="420">

You can drag off the visible area. Reset brings it home.

### 4. Pinch

<img src="images/iPhone-03-pinch-zoomed-blue.png" alt="Pinch-zoomed" width="280">

Two fingers, pinch out to grow, pinch in to shrink. The `Scale` field tracks the live magnification. Scale clamps between **0.4** and **4.0** at the gesture's end so the cube can't disappear or eat the screen.

### 5. Rotate

The same two fingers rotate. The `Angle` field reports degrees from upright. Pinch and rotate run *simultaneously* — both gestures are wrapped in `SimultaneousGesture`, so a real two-finger move can scale and rotate at once. Drag joins them too: drag + pinch + rotate compose into a single combined gesture.

<img src="images/iPad-06-pinch-rotate-blue.png" alt="Pinch and rotate composed" width="420">

### 6. Long-press

<img src="images/iPhone-05-long-press-orange.png" alt="Long-press toggles orange" width="280">

Hold for 0.4 seconds. The cube flips from blue to orange. Hold again to flip it back. The color toggle is the visible signal that long-press is its own gesture, distinct from tap.

### 7. Reset

<img src="images/iPhone-06-after-reset.png" alt="After Reset" width="280">

Tap **Reset** in the toolbar. Every state — offset, scale, rotation, color, tap counter — springs back to zero in one animation. Reset uses a single `withAnimation` block so all state changes interpolate together.

---

## What's Inside (Under the Hood)

The app surfaces its own developer notes inside an **Under the Hood** sheet — open the **ⓘ** menu and tap **Under the Hood**. Five notes:

1. **Why TouchAndMove exists** — the chapter purpose
2. **One shape, two state lanes** — committed value vs in-flight value, why we keep both
3. **Composing gestures** — `SimultaneousGesture` for drag/pinch/rotate, separate modifiers for tap and long-press, why these belong apart
4. **Spring physics, not linear curves** — `response` and `dampingFraction` and what they actually mean
5. **Distribution** — why this app is GitHub clone-and-build, not App Store

The same five notes are also in `DeveloperNotes.swift` so you can read them in source.

---

## File Map

```
TouchAndMove/
├── TouchAndMoveApp.swift      // @main, plain WindowGroup, no SwiftData
├── ContentView.swift          // The playground — gesture wiring + readout
├── DeveloperNotes.swift       // Five notes, used by Under the Hood
├── UnderTheHoodView.swift     // Sectioned list of the notes
├── AboutView.swift            // Icon, attribution, links
├── Info.plist
├── TouchAndMove.entitlements
└── Assets.xcassets/
    ├── AppIcon.appiconset     // light + dark, 1024×1024 (no tinted)
    ├── AppIcon-About.imageset // light icon for About sheet
    ├── AccentColor.colorset
    └── Contents.json
```

Five Swift files, multiplatform target (iOS + iPad + Mac), iOS 26.4 minimum.

---

## Troubleshooting

**The cube didn't move when I dragged.**
Drag must start *on the cube*, not on the gradient background. Gestures attach to the shape, not the screen.

**Pinch and rotate don't work in the simulator.**
The simulator can fake them: hold ⌥ Option and drag for pinch; hold ⌥ Option + ⇧ Shift and drag for rotate. They feel nothing like the real thing. Run on a real iPhone or iPad.

**The cube grew too small or too big and disappeared.**
Scale is clamped to the range 0.4–4.0 *at the end* of a pinch. While you're actively pinching, the live scale can briefly exceed those bounds. Release to settle.

**I don't see "Touch & Move" at the top of the screen on iPad.**
On iPad in landscape, the navigation title hides because there's no narrow bar to render it inline. The toolbar buttons (**Reset** and **ⓘ**) are still in the top-right corner. On iPhone the title shows.

**Reset isn't reversing the long-press color toggle.**
It does — Reset clears every state, including `isLongPressed`. If the cube still looks orange after Reset, screenshot the readout — `Taps` should be 0, `Scale` should be 1.00, `Offset` should be 0,0.

---

## Figures

Every figure used above, plus a few extras, in one table.

| # | Figure | What it shows |
|---|---|---|
| 1 | <img src="images/iPad-01-initial-state.png" width="180"> | iPad. Initial state. Cube centered. All four readout values at zero. |
| 2 | <img src="images/iPad-02-after-tap-1.png" width="180"> | iPad. After one tap. Counter on cube and `Taps` in footer both read 1. |
| 3 | <img src="images/iPad-03-after-tap-2.png" width="180"> | iPad. After two taps. Counter at 2, scale and angle still zero — tap doesn't change those. |
| 4 | <img src="images/iPad-04-drag-right.png" width="180"> | iPad. Dragged right. `Offset 437, -6`. The spring catches the release. |
| 5 | <img src="images/iPad-05-drag-bottom-left.png" width="180"> | iPad. Dragged to the bottom-left. `Offset -472, 176`. Off the visible center; Reset brings it home. |
| 6 | <img src="images/iPad-06-pinch-rotate-blue.png" width="180"> | iPad. Pinched and rotated together. `Scale 3.54 · Angle 28°`. SimultaneousGesture in action. |
| 7 | <img src="images/iPad-07-long-press-orange.png" width="180"> | iPad. Same transform, color toggled to orange after a 0.4-second hold. |
| 8 | <img src="images/iPad-08-max-scale-rotation.png" width="180"> | iPad. `Scale 4.00 · Angle 56°` — scale clamped at the upper limit, cube nearly fills the canvas. |
| 9 | <img src="images/iPhone-01-initial-with-notification.png" width="180"> | iPhone. Real-device launch with a Time Sensitive notification overlaid by iOS — the app underneath is unaffected. |
| 10 | <img src="images/iPhone-02-initial-clean.png" width="180"> | iPhone. Clean initial state. The "Touch & Move" inline title is visible because iPhone uses inline navigation. |
| 11 | <img src="images/iPhone-03-pinch-zoomed-blue.png" width="180"> | iPhone. Pinch only. `Scale 3.28 · Angle 27°`. Cube fills most of the screen. |
| 12 | <img src="images/iPhone-04-drag-while-zoomed.png" width="180"> | iPhone. Drag *while* still pinched. `Offset -79, -40 · Scale 3.28`. Composed gestures run together. |
| 13 | <img src="images/iPhone-05-long-press-orange.png" width="180"> | iPhone. Same transform, long-press flipped color to orange. |
| 14 | <img src="images/iPhone-06-after-reset.png" width="180"> | iPhone. After Reset. Every value back to zero in one spring. |

---

## Icons

| Light | Dark |
|---|---|
| <img src="images/icon-light.png" width="120"> | <img src="images/icon-dark.png" width="120"> |

A blue cube with directional arrows and a tap-hand. The cube is the manipulable object, the arrows are the drag axes, the hand is the touch input. (No tinted variant — Michael's apps don't ship tinted icons.)

---

## License

GPL v3. Share and share alike, attribution required.

## Feedback

Open an issue on the GitHub repo. Email [michael.fluharty@mac.com](mailto:michael.fluharty@mac.com) for direct feedback.

## See Also

- *Claude's X26 Swift 6 Bible*, Build-Along 09: TouchAndMove
- Build-Along 10: DragBetweenWindows (the next gesture chapter — drag content between separate windows)
- The Lexicon entries for `DragGesture`, `MagnifyGesture`, `RotateGesture`, `SimultaneousGesture`
