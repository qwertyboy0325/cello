# Cello

Cello is a desktop coloring tool in development for hand-drawn 2D animation. It brings line repair, region filling and frame review into one workspace.

**Alpha 0.1 · Internal prototype**

This public repository tracks development milestones. The source code and builds are private. There is no public download or open-source license at this stage.

## What works in the prototype

The built-in five-frame scene, *Cloud Courier*, lets us test an artist’s workflow from the first fill to a correction several frames later.

- Pick a palette color or sample directly from the canvas.
- Fill enclosed regions, choose whether color lines act as boundaries, and close small horizontal or vertical gaps.
- Switch between paint and main-line editing, then draw corrections with the pencil.
- Pan, zoom and move between frames using a thumbnail strip.
- Undo and redo edits independently on each frame.

## Validation

The desktop prototype builds on macOS and Windows. Engine and editor tests pass on both platforms. Interactive checks on macOS covered filling, sampling, switching planes and frames, and using the undo and redo controls. Windows interaction testing is still pending.

## Current limitations

The prototype works with the built-in scene only. Changes live in memory and disappear on exit. File import and export, crash recovery, color-managed display, tablet pressure and editable PaintMan TGA interchange remain unverified or unavailable.

## Next milestones

- Check the Windows editing workflow and tablet input.
- Test larger scenes and measure the time from input to visible updates.
- Validate file interchange and recovery with authorized test material.
