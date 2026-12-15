# ZERO HOUR — D-pad + VR button layout + controller restart

This version is based on the teammate revision and keeps the D-pad calibration support.

## Run locally

1. Open a terminal in this project folder.
2. Start a local web server:

   ```powershell
   py -m http.server 8000
   ```

3. Open <http://localhost:8000> in Chrome or Edge.

## Controller controls

- Left stick: move.
- Right stick: look around.
- A: interact / confirm / restart after the mission ends.
- B: close a clue, exit keypad mode, or cancel a restart prompt.
- Y: enter or exit keypad mode (default mapping).
- D-pad: navigate the keypad while keypad mode is active.
- Start: pause / resume; also restarts after the mission ends.
- View / Back: open the restart confirmation during gameplay (default button index 8).
- X: hint (default mapping).
- Left-stick click / calibrated button: sprint.

## Restart during gameplay

1. Press the controller's **View / Back** button.
2. The mission pauses and a restart confirmation appears.
3. Press **A** to restart from the beginning.
4. Press **B** or **Start** to cancel and return to the game (or remain paused if it was already paused).

The keyboard shortcut **R** opens the same confirmation. The on-screen RESTART control also opens it.

After the mission has ended, press **A**, **Start**, or **View / Back** to reload the game.

## D-pad setup

If the D-pad does not work immediately, choose **CONTROLLER SETUP** and complete the wizard. It includes separate UP, DOWN, LEFT and RIGHT steps and saves button-based or axis/hat-switch mappings in browser local storage.

## VR button visibility

The controller status label has been moved above the lower-right VR entry button, with a width limit and ellipsis so a long controller name cannot cover the button.

## Notes

- The A-Frame experience loads from the A-Frame CDN, so an internet connection is required.
- Actual controller indexes can vary by controller mode and browser. Use Controller Setup if the default mapping does not match your device.
- The Gamepad API uses the browser-reported gamepad mapping. Physical GP12/Android/VR testing is still recommended.
