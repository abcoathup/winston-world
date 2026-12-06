# Winston World

A blocky, gothic 3D creature-collecting game for iPhone and iPad.

Winston walks the Castle, the Graveyard, the Haunted House and the Swamp, traps dangerous creatures with his bubble gun, and walks into the bubble to collect them. There are 22 kinds to find. Mind the pink fairy.

## Play

Open the GitHub Pages site for this repo, or serve the folder and open `index.html`.

- Left thumb: walk (pull back to turn around)
- Right thumb: look
- Bubble button: fire (hold and drag to aim while shooting)
- View button: switch between third and first person

Each map also hides three gold skulls, spare hearts, and a key to a locked room. Completing a map unlocks a bubble colour, and catching all 22 creatures opens the Dragon's Lair.

## Notes

- `index.html` is the whole game. `three.min.js` (three.js r128, MIT licence) and `metal-mania.woff2` (Metal Mania, SIL Open Font Licence) are bundled so nothing loads from outside.
- `sw.js` caches the files, so after one visit the game works offline, including from the Home Screen.
- Progress is saved in the browser on the device.
