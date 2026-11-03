SOLAR SYSTEM — SCIENCE EXPO / POLISHED UI EDITION

FILES TO PUT IN THE ROOT OF YOUR GITHUB REPOSITORY:
  index.html          — 3D preview + optional Android advanced WebXR AR
  marker.html         — unified camera AR for iPhone Safari + Android Chrome
  print-marker.html   — printable HIRO marker

REPOSITORY: https://github.com/Ashwath1427/AR
LIVE WEBSITE: https://ashwath1427.github.io/AR/
CAMERA AR: https://ashwath1427.github.io/AR/marker.html?v=expo-ui-final1

UPDATING GITHUB:
1. Download and unzip this package on your Mac.
2. Open the GitHub repository. Replace the 3 HTML files in its root.
3. Commit changes, wait for GitHub Pages deployment.
4. Open the camera AR link above in Safari (iPhone) or Chrome (Android).

CAMERA AR CONTROLS:
- Start with SCAN HIRO MARKER, or PLACE WITHOUT MARKER.
- In manual mode tap the camera view to place the Solar System.
- Drag with one finger to move; pinch to resize; twist to rotate.
- Main controls: size, start/pause orbits, lock/unlock edits.
- Tap Adjustments to reveal height, rotation, reset and manual distance.
- Tap More for Print HIRO, 3D preview, Restart and Resume Camera.
- The page remembers the adjustments on the same browser.

IMPORTANT LIMITATIONS:
- HIRO marker mode requires a visible, sharply printed marker for reliable
  position tracking; losing the marker can interrupt or shift the model.
- Manual mode is fixed to the phone screen, NOT anchored to the physical table.
- Android advanced WebXR tabletop mode can sometimes obtain a spatial anchor;
  its approximate floating fallback is not physically table-anchored.
- iPhone Safari does not support the same native WebXR immersive-ar mode.
- Some lighting is required; no browser AR mode is guaranteed to work in darkness.

TESTING:
- HTML/JS syntax, duplicate IDs and UI controls checked programmatically.
- Real camera tracking must be tested on actual iPhone and Android hardware.
