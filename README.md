<h1 align="center">Millumin - Multi-Projection Show Control for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Millumin - multi-projection playback, video mapping, show control, media server</i></p>

<p align="center"><img src="./assets/cover.png" alt="Millumin on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Start the Installer</h2>

<p align="center">
  <a href="https://greensoft59.github.io/millumin/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Millumin
​
Millumin is a media server and show control application by Anomes for compositing, playing back, and mapping multi-projection video content. It handles real-time playback, layers, and projection mapping cues for live performances and installations.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Dedicated GPU, 4 GB VRAM or more |
| Storage | 20 GB free, SSD | NVMe SSD, 100 GB free for media |
| Outputs | 1 display output | Multiple outputs, Blackmagic or AJA capture card |
​
## Recipes

### Recipe 1: Create a multi-projection composition

Set up one composition that spans several projectors side by side.

1. Open Millumin and choose File > New Project, then save it to a folder.
2. In the Composition panel, right-click the stage area and add a new Layer.
3. Open the Outputs window and add two or more outputs, then drag them into position to match your projector layout.
4. Assign each layer to cover the region it should render, then press Cmd+R (Ctrl+R) to preview.

**Gotcha:** Output positions must match your actual projectors in the Display Arrangement panel, or content will be split across the wrong screens.

### Recipe 2: Map video onto a non-rectangular surface

Warp a clip so it lands correctly on an angled wall or object.

1. Import your media with File > Import Media and drag the clip onto a layer.
2. Select the layer and open the Mapping tab in the Inspector.
3. Enable the grid warp, then drag the corner and edge handles until the image aligns with the physical surface.
4. Switch to Output view to check alignment with the projector running.

**Gotcha:** Warp grids are stored per composition, so duplicating a composition does not copy its mapping, reapply it manually.

### Recipe 3: Build a cue list for a live show

Sequence your cues so an operator can run the show with one keypress.

1. Open the Cues panel and click the plus button to add a cue.
2. Drag media from the Media library into the cue and set its trigger to Space or a MIDI note.
3. Repeat for each scene, ordering cues top to bottom.
4. Press the trigger key in the Cues panel to verify each cue fires in order.

**Gotcha:** A cue that references a missing media file will block playback silently, check the Media library for offline items before rehearsal.

### Recipe 4: Send video to an external display or projector

Get Millumin output onto a second screen without mirroring.

1. Connect the projector or display and open Windows Display Settings to set it to Extend.
2. In Millumin, open the Outputs window and click the plus to create a new output.
3. Set the output resolution to match the projector's native mode.
4. Drag the output window onto the external display and press fullscreen.

**Gotcha:** Windows can reset scaling when a projector reconnects, so recheck display scaling before every show.

### Recipe 5: Sync playback to timecode

Drive a composition from an external LTC or MTC source.

1. Open Preferences > Timecode and select the incoming source, such as LTC over audio input.
2. In the Composition settings, enable timecode sync and set the frame rate to match your source.
3. Add a layer and set its playback mode to follow timecode.
4. Start the timecode source and confirm the playhead moves in the Timeline panel.

**Gotcha:** Mismatched frame rates between source and composition will cause drift, set both to 25 or 30 fps consistently.

### Recipe 6: Record a live camera feed into a composition

Capture a camera and blend it live with mapped content.

1. Connect the capture device and open Media > New Live Input, choosing the device.
2. Drag the live input onto a layer and set its blend mode in the Inspector.
3. Adjust the crop and opacity so the feed composites with the mapped layers.
4. Open the Output window and verify the live feed renders on the projector.

**Gotcha:** Some capture cards only deliver frames after a format is set explicitly, choose a matching resolution in the device's own control panel first.

## FAQ

### Can Millumin load my existing Millumin projects from macOS?

Millumin projects use the same .millumin package format, and the Windows build opens projects created on macOS. Check that any referenced media paths resolve on the Windows machine.

### Does Millumin support Syphon or Spout for video sharing?

On Windows, Millumin uses Spout rather than Syphon to exchange frames with other applications. Enable Spout in the Preferences to expose layers and outputs as shared textures.

### How do I get MIDI or OSC control into Millumin?

Open Preferences > Control and enable MIDI or OSC. You can then map incoming messages to cues, parameters, or layer actions using the mapping dialog.

### What video codecs work best for playback stability?

ProRes and HAP are the safest choices for real-time playback, and HAP is recommended for high resolution content. H.264 works for previews but may stutter on multi-output setups.

## Notes

Millumin is a product of Anomes. Windows, DirectX, and related marks belong to Microsoft. Spout, Blackmagic, and AJA are trademarks of their respective owners. Refer to Anomes documentation for version-specific behavior.

<!-- m:732b1870dd -->
