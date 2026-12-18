# Fender Motion 32 Mod & Manager App for Fender Studio Pro 8 (Studio One)

A custom device script modification and Windows companion editor (Motion 32 Manager) for the Fender Motion 32 MIDI controller in Fender Studio Pro 8 (and PreSonus Studio One).

# Key Features & Controller Script Fixes

  Persistent Scale & Chord Modes (Scale Lock): 
  Selected scales and chord progressions stay active on the 32 pads when switching back to Song, Plugin, or Mix mode instead of resetting to Chromatic. Includes Chromatic directly in the Scale menu for quick switching.

  Load 3rd-Party VST2 & VST3 Plugins from the Add Menu: 
  Unlocks the two unused top LCD buttons in the controller's Add menu to create dedicated tabs for your 3rd-party instruments (VSTi) and effects (FX).

  16 Control Link Pages (128 Knobs per Plugin): 
  Expands the Control Link focus mapping limit from 8 pages (64 parameters) up to 16 pages (128 parameters).

  Custom Knob Labels & RGB LED Ring Colors: 
  Rename cryptic VST parameter names (up to 10 characters per plugin) and assign custom colors to the LCD text, on-screen graphic pot, and physical LED ring around each rotary encoder. Unmapped encoders are dimmed with the "Assign" label removed.

  1-Click Plugin Window Toggle: 
  Pressing the Plugin button opens the active track's plugin GUI, and pressing it again closes it without needing Shift + Plugin.

  Expanded Scales & Chord Progressions: 
  Unlocks hidden built-in scales and expands custom scale/chord list limits to 500 entries.

  
# Motion 32 Manager (Windows Companion App)

• Built-in VST3 & VST2 GUI Host + Parameter Learn: Open your synth's actual interface right inside the manager (running in an isolated child process), tweak any knob on the plugin, and drag-and-drop the captured parameter straight onto your Control Link slots.

• Plug-in Manager with Studio Pro Thumbnails: Scans your Studio Pro VST2/VST3 database, displays your plugin thumbnails on cards, and shows a live OLED preview of your Add menu tabs.

• Control Link Simulator (16 Pages): Drag-and-drop knobs and pages, double-click page titles to rename them, and customize LED colors.

• Interactive Hardware Preview & Live Audio: Photorealistic Motion 32 preview with live OLED screen, touch strips, 12-key piano scale editor, 4x4 chord progression builder (with .mid import and 280 genre presets), plus instant audio preview with 20 pad sounds and octave shifting.

• 1-Click .zip Backup & Restore: Back up all modded scripts and .surfacedata mappings before updating Fender Studio Pro 8.


<img width="2230" height="1259" alt="1" src="https://github.com/user-attachments/assets/74f088a2-6da3-49f4-a18b-003c289ef42b" />

<img width="2249" height="1267" alt="2" src="https://github.com/user-attachments/assets/9f3e2f54-7427-43cf-ad87-d15e432835b5" />

<img width="2227" height="1251" alt="3" src="https://github.com/user-attachments/assets/be99cf80-6d7a-458b-be06-f8099599c41a" />

<img width="2236" height="1266" alt="4" src="https://github.com/user-attachments/assets/3dd58676-4793-4d02-a00a-0b10f12d7bf4" />

<img width="824" height="1088" alt="Guides" src="https://github.com/user-attachments/assets/6fda499c-f50b-4a71-b1d8-c8c79e4039bd" />


Quick Installation (Windows 10 / 11)

1. Back up your original folder: C:\Program Files\Fender\Studio Pro 8\devices\Fender\Motion 32\

2. Copy the modded files from 1_Device_Files into that directory.

3. Run Motion32Manager.exe as Administrator (required to write inside Program Files; .bak backups are created automatically).

4. Close Fender Studio Pro 8 before modifying .surfacedata knob assignments directly in the simulator.


