# Four Track

A dead-simple guitar looper: record a riff, it loops, play over it, stack up to four layers.
One file (`index.html`), no install, no build. Runs in Chrome.

**Live:** https://four-track.vercel.app

![Three layers looping](screenshots/layers.jpg)

![Recording a fourth layer](screenshots/recording.jpg)

## Using it

1. **Start** connects the mic or interface (Chrome asks permission once).
2. **Record**, then play. Recording begins on the first note, so there's time to get back to the guitar.
3. Press again at the end of the riff and it loops straight away.
4. **Add layer** records on top (up to 4). **Undo** removes the last layer. **Stop** / **Play**.

Keys: `Space` / `Enter` / `→` / `PageDown` = big button · `←` / `PageUp` = undo · `Esc` = stop.
Any USB foot switch or Bluetooth page-turner pedal that types those keys works with no setup.

## Setup tips for Ubuntu

- **Electric through the interface:** turn on the interface's *Direct Monitor* and plug headphones into
  the interface. In Ubuntu Settings → Sound, set the interface as the **output** too, so the loop plays in
  the same headphones. Either input socket works; the app keeps whichever side has the guitar on it.
- **Acoustic into a mic:** use headphones once you start adding layers, or the speakers bleed into the mic.
- Pick the input from the dropdown at the top right; it's remembered.

## If layers sound slightly late or early

The browser can only estimate the delay. To nudge it, open the browser console on the page and run
`localStorage.setItem('ft-nudge-ms', '20')` (positive if layers land late, negative if early), then reload.
If this is ever needed, it's the cue to build a proper "tap along" calibration.

## Not in v0 (add only when he asks)

Saving / downloading loops · volume per layer · output device picker · drums or click.
