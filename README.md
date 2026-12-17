# Fender Motion 32 script for Studio Pro 8 + built a small Windows app to manage custom VSTs, knob colors, scales & chordsender-Motion-32-Mod

What the mod changes on the controller:

Scales & Chords stay active: When you pick a scale or chord progression and go back to Song, Plugin, or Mix view, the pads actually keep your scale/chords instead of resetting to Chromatic. I also added Chromatic directly into the Scale list so you can switch back to a normal keyboard layout whenever you want. (Drum tracks, Sequencer, and Launcher still work normally).

2 extra tabs in the Add menu: Unlocked the two unused top LCD buttons in the Add menu—one for 3rd-party VSTi synths (VST2 & VST3) and one for 3rd-party effects.
<img width="2230" height="1259" alt="1" src="https://github.com/user-attachments/assets/74f088a2-6da3-49f4-a18b-003c289ef42b" />

Custom knob names & colors: You can rename cryptic VST parameters (up to 10 chars) per plugin and assign custom colors to them. It changes the text color, the on-screen pot, and the physical LED ring around the knob.

16 Control Link pages: Bumped the Control Link limit from 8 pages (64 knobs) up to 16 pages (128 knobs) per plugin.
<img width="2249" height="1267" alt="2" src="https://github.com/user-attachments/assets/9f3e2f54-7427-43cf-ad87-d15e432835b5" />

More scales & progressions: Unlocked some hidden built-in scales and raised the custom scale/chord list limits to 500.

What the companion app (Motion 32 Manager) does:

Scans your Studio Pro VST2/VST3 database so you can add/reorder plugins in the Add menu with a click.

Lets you scan VST parameters, rename them, and pick LED colors using a 2x4 visual preview of your 16 Control Link pages (you can double-click empty slots to assign parameters directly).

Includes a 4x4 chord progression builder, .mid file importer, and a bunch of preset progressions sorted by genre (Dub Techno, Synthwave, Prog House, Ambient, etc.).
<img width="2227" height="1251" alt="3" src="https://github.com/user-attachments/assets/be99cf80-6d7a-458b-be06-f8099599c41a" />

Has a 12-key custom scale editor with a 32-pad preview.
<img width="2236" height="1266" alt="4" src="https://github.com/user-attachments/assets/3dd58676-4793-4d02-a00a-0b10f12d7bf4" />

Has a 1-click .zip backup/restore button so Studio Pro updates don't wipe your setup.

Supports English and Polish, dark UI.

Quick install notes:

Back up your original Motion 32 folder from C:\Program Files\Fender\Studio Pro 8\devices\Fender\ first!

Copy the modded files from 1_Device_Files into that folder.

Run Motion32Manager.exe as Admin (needed because the device folder is inside Program Files; the app creates .bak backups automatically before saving anything). Note: Windows SmartScreen will probably pop up since it's an unsigned indie .exe—just hit "More info" -> "Run anyway".

Close Studio Pro 8 before editing knob assignments in the 2x4 simulator, otherwise Studio Pro will overwrite the .surfacedata file when it closes.
