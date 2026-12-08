# ZERO HOUR — VR Escape Room

A small browser-based escape-room experience built with **A-Frame** and plain HTML, CSS, and JavaScript for an Emerging Technologies module project.

The player is locked inside a futuristic research facility. Find the clues, recover the four-digit security code, unlock the exit, and escape before the countdown reaches zero.

## Features

- A 3D research-facility environment built with A-Frame.
- A mission briefing and start screen.
- A five-minute countdown that starts when the mission begins.
- Three interactive clue locations: the research log, terminal, and power core.
- A clickable security keypad with button sounds and success/error feedback.
- A sliding exit door with a status-light change when unlocked.
- Ambient electronic audio and animated emergency lighting.
- A mission-complete screen after the player passes through the exit.

## Requirements

- A desktop or laptop with a modern browser (Chrome or Edge recommended).
- Python 3 installed (used only to serve the project locally).
- An internet connection to load the A-Frame library from its CDN.

There is no Node.js installation, package manager, build step, database, or backend required.

## Run locally on Windows

1. Download the repository using **Code → Download ZIP**, then extract it, or clone it with Git.
2. Open the project folder in File Explorer.
3. Open PowerShell or the VS Code terminal in that folder.
4. Start a local web server:

   ```powershell
   py -m http.server 8000
   ```

   If `py` is not recognised, try:

   ```powershell
   python -m http.server 8000
   ```

5. Open this address in Chrome or Edge:

   <http://localhost:8000>

6. To stop the server, return to the terminal and press `Ctrl + C`.

> Do not open `index.html` directly as a `file://` URL. Use the local server command above so the browser loads the experience through HTTP.

## Controls

- **W / A / S / D** — move around the facility.
- **Mouse movement** — look around.
- **Mouse click** — interact with highlighted/interactive objects and keypad buttons.
- **START MISSION** — begin the countdown and ambient audio.

For best results, click inside the browser window before using the movement keys.

## How to play

1. Read the mission briefing and select **START MISSION**.
2. Explore the facility and inspect the three clue locations.
3. Use the clues to work out the four-digit security code.
4. Approach the keypad, enter the code, and select **OK**.
5. When the exit unlocks and slides open, move through the doorway to complete the mission.

<details>
<summary>Spoiler: security code</summary>

The code is **0907**:

- Facility sector: `09` (terminal clue)
- Research log number: `07` (power-core/database clue)

</details>

## Technology

- [A-Frame 1.8.0](https://aframe.io/) — browser-based 3D / WebXR framework, loaded from the A-Frame CDN.
- HTML5
- CSS
- JavaScript
- Web Audio API for generated sound effects and ambience

## Hosting it for friends

The repository makes the source code public. To let friends open the experience as a website without running a local server, enable **GitHub Pages**:

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. After GitHub Pages finishes publishing, share the website URL shown on that page.

GitHub Pages serves the project over HTTPS. Immersive headset/WebXR behaviour depends on the browser and compatible VR hardware; the desktop browser experience is the primary tested workflow for this project.

## Project structure

```text
zero-hour-vr-escape-room/
├── index.html    # Complete application (HTML, CSS, JavaScript, A-Frame scene)
├── README.md     # Setup, controls, gameplay, and publishing instructions
└── .gitignore    # Common local/editor-generated files to ignore
```

## Notes

- The project loads A-Frame from an external CDN, so an internet connection is required when opening the app.
- This is a learning/demo project, not a production security system. The keypad code is stored in client-side JavaScript and is visible in the source.
