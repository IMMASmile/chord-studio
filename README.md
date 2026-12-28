# Chord Studio · Phase 1

Open **dist/index.html** in Chrome, or open the separate **Chord-Studio.html** file. Both contain the same offline studio. No package installation, account, network connection or microphone is needed to play. The top-level index.html is the development entry point.

## Try a sketch

1. Press **Space** or click the gold Play button to hear the four manual chords from the brief. The gold keys and active card follow the sound.
2. Choose a card. Set a root and chord type in **Chord editor**. Adjust the inversion, root octave and number of beats. Click the large chord name to hear it again.
3. Click **Add chord** to append a C major chord, then edit it. Use the copy button to insert a duplicate after the current card. Drag the cards or use the small chevrons above them to reorder.
4. Play the instrument with a mouse, touch or the computer keyboard. Select **88 keys** for the entire A0–C8 range. Click the keyboard icon beside Labels to show typing keys. Hold Shift for sustain.
5. Use the title menu to rename, create, open or reset a sketch. **Save project** downloads a portable .chord.json file. Open that file from the title menu on another device.

The browser saves one active sketch locally. Its availability depends on the browser profile and file location. Keep a downloaded copy before switching projects, moving the app or clearing browser data.

## Keyboard controls

| Key | Action |
| --- | --- |
| Space / Esc | Play or pause / stop and rewind |
| A S D F G H J K | White keys beginning at C |
| W E T Y U | Black keys |
| Z / X | Lower or raise the typing octave |
| Shift | Hold for sustain |
| Left / Right | Select adjacent chords |
| N / Ctrl+D / Delete | Append / duplicate / remove a chord |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Ctrl+S | Save a portable project |
| ? | Show all keyboard shortcuts |

## Developer commands

Use Node 22.18 or newer. Install dependencies with npm install for source development. The included offline build is already runnable.

| Command | Purpose |
| --- | --- |
| npm run dev | Start the Vite development server |
| npm run typecheck | Check strict TypeScript |
| npm run lint | Check the project's TypeScript source rules |
| npm test | Run the music model tests |
| npm run build | Build the Vite web version |
| npm run offline | Write the self-contained dist/index.html from the same modules |
| npm run test:browser | Test the offline build in installed Chrome with Playwright |
| npm run preview | Serve the offline build on the loopback interface |

Run the offline build after the Vite build if you want to double-click dist/index.html. They share an output directory. Test the web build through an HTTP server.

## Scope

Manual chords, piano playback and local projects are the Phase 1 deliverables. The three instrument options use synthesized sound. The selected chord name reflects manual edits. Live chord recognition, MIDI import, USB MIDI input, composition templates and video rendering are later work. See TASKS.md for the full sequence and PROGRESS.md for verification details.

The offline build includes React and ReactDOM 18.3.1 under the MIT license and Lucide icon data under the licenses in vendor. All executable assets are local.
