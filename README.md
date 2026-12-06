# Coach Board

Offline basketball coaching board for iPad (Safari, landscape).

## Put it on the iPad (one time, needs Wi-Fi)
1. Open the app's web address in **Safari** on the iPad.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open it once from the new **Coach Board** icon while still on Wi-Fi. That saves a copy on the iPad.
4. From then on, always open it from the Home Screen icon. It works with no internet.

Note: plays you save live inside the Home Screen app. Safari tabs keep a separate copy, so stick to the icon.

## Using it
- **Court** (top left): Half or Full court.
- **Offense** (top right): tap a play to load it, tap **+** to save the current green dot spots as a new play, tap **×** then **Delete** to remove one.
- **Opp** (middle right): one tap shows or hides the 5 black opponent dots.
- **Inbound** (top right, second): inbound plays, works like Offense.
- **Defense** (top right, third): same as Offense. In full court, defense loads at the other end.
- Tap a play again to reset the dots to its starting spots. Drag the ☰ handle to reorder plays.

## Restyling the court later
All court colors live in the `THEME` block at the top of the script in `index.html`.

## Files
`index.html` (the whole app), `sw.js` (offline copy), `manifest.webmanifest` + `icons/` (Home Screen icon).

- **Flip #s** (bottom left): turns the dot numbers and center logo upside down for huddles. Tap again to flip back.

## Drawing tools (left side)
- **Undo** (top circle): instantly removes the last arrow, line or ball you added. No need to turn it on.
- **Black arrow**: player movement. **Blue dashed arrow**: pass. Tap to turn on (it blinks), then drag on the court. Starting on a player draws the arrow out of that player.
- **Basketball**: tap anywhere to drop the ball, or tap a player to give them the ball. One ball at a time: drag it anywhere, and the ball circle fades until it is removed.
- **Eraser**: first tap turns it on, then tap any arrow or ball to remove it. Tap the eraser again to clear everything.
- **Red line**: freehand red line wherever you drag.
- Tap a blinking tool again to turn it off. Players can be dragged when no arrow tool is on.
