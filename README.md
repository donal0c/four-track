# Four Track

**Arm the looper, put both hands back on the guitar and play. Recording starts on your first note.**

[Try Four Track in Chrome](https://four-track.vercel.app)

![Three guitar layers looping together](screenshots/layers.jpg)

Close the loop at the end of the riff, then add up to three more parts. A keyboard or compatible foot pedal can handle recording, undo and stop while you play. The whole looper fits in one HTML file.

![Recording the fourth part](screenshots/recording.jpg)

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


## Limits

Loops are for the current session. There is no audio export, individual layer volume, output picker or built-in click.
