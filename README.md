# Sudoku

A small, dependency-free Sudoku game in a single HTML file. Open `index.html` in a browser and play. There's nothing to install or build.

## Features

- **Puzzle generator.** Every puzzle is freshly generated and checked to have exactly one solution. Four difficulties: Easy, Medium, Hard and Expert.
- **Game Mode and Edit Mode.** Game Mode is for entering answers. Edit Mode fills every empty cell with its possible candidates, and tapping a number turns a candidate on or off.
- **Smart notes.** Placing a number clears that cell's notes and removes the number from the notes of its row, column and box.
- **Undo.** Steps back one action at a time and restores any notes that were cleared.
- **Check and Hint.** Check counts your wrong cells. Hint reveals one correct cell and costs points.
- **Scoring.** Points for correct entries, penalties for mistakes and hints, and a time bonus when you finish. All of it is scaled by difficulty.
- **Auto-save.** Your game in progress is saved to `localStorage` and comes back after a reload, a discarded tab or a computer that went to sleep. The timer pauses while the tab is hidden.
- Light and dark themes that follow your system setting. Works with a mouse, touch or keyboard.

## Install as an app

**Play it here: https://veyyunni-eng.github.io/sudoku/**

It can be installed like an app. Once installed, it runs full-screen with its own icon and works offline.

- **iPhone or iPad:** open the link in Safari, tap **Share**, then **Add to Home Screen**.
- **Android or desktop Chrome/Edge:** use **Install app** from the browser menu.

## Keyboard

| Key | Action |
| --- | --- |
| `1`–`9` | Enter a number, or toggle a note in Edit Mode |
| `Backspace` / `Delete` / `0` | Erase |
| Arrow keys | Move the selection |
| `Ctrl/Cmd + Z` | Undo |

## Running locally

```sh
open index.html          # macOS
# or serve it:
python3 -m http.server   # then visit http://localhost:8000
```

## Hosting on GitHub Pages

In the repo's **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. The game will be live at `https://<your-username>.github.io/<repo-name>/`.

## License

[MIT](LICENSE)
