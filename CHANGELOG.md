# Changelog

A big update raises the second number, a small one the third.

## 1.0.0 - 2026-12-29
- First release on GitHub.
- The client updates itself: new versions are downloaded in the main menu, with a window that shows the progress and what is new, and installed when you close the game. Settings > General > Updates turns it off.
- Updates are only accepted when they carry the signature of the client's maker and their checksum is right.
- New Black Hole theme, computed for this client. It is downloaded once before the first start, so the jar is much smaller.
- The fonts Aurebesh, Eisenkraft and Enchanting are gone, because they may not be passed on. Fonts installed on your computer can still be picked.
- Safer: messages only ever go to the client's own relay, the Minecraft sign-in is never passed on to another address, and the script for the music display is no longer kept as a file.
