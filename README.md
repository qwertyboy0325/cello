# Cello

Cello is a desktop coloring tool in development for hand-drawn 2D animation. It brings line repair, region filling and frame review into one workspace.

**Alpha 0.1 · Internal prototype**

This public repository tracks development milestones. The source code and builds are private. There is no public download or open-source license at this stage.

## What works in the prototype

The built-in five-frame scene, *Cloud Courier*, lets us test an artist’s workflow from the first fill to a correction several frames later.

- Pick a palette color or sample directly from the canvas.
- Fill enclosed regions, choose whether color lines act as boundaries, and close small horizontal or vertical gaps.
- Optionally paint the first adjacent pixel layer of the sample’s red guides while keeping them as fill boundaries. This experimental mode can leave part of a thick line visible.
- Toggle an alpha check with **Ctrl+B** or **Cmd+B**. Opaque white counts as painted. Sampling and undo history stay unchanged.
- Switch between paint and main-line editing, then draw corrections with the pencil.
- Pan, zoom and move between frames using a vertical frame strip.
- Undo and redo edits independently on each frame.

## Paint workspace

The current alpha uses a dark, canvas-centered layout. Tools, fill settings and a light table sit on the left. Reference art, a color chart, a magnified pixel view, layers and frame previews sit on the right.

Press **Tab** to switch groups of ten colors, **Q** to switch editing planes, or **Enter** to hide the panels. Panels can be moved and restored from the Window menu.

## Validation

The desktop prototype builds on macOS and Windows. The latest release-mode run passed 41 engine tests and 21 desktop tests on each platform. Automated coverage includes switching color groups with Tab and then changing planes with Q, compositing across tile boundaries, and retaining edit history after undoing and starting a new branch. Interactive checks on macOS covered filling, sampling, switching planes and frames, and using the undo and redo controls. Windows interaction testing is still pending.

## Current limitations

The prototype works with the built-in scene only. Changes live in memory and disappear on exit. File import and export, crash recovery, color-managed display, tablet pressure and editable PaintMan TGA interchange remain unverified or unavailable.

## Next milestones

- Check the Windows editing workflow and tablet input.
- Test larger scenes and measure the time from input to visible updates.
- Validate file interchange and recovery with authorized test material.
