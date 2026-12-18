# Cello

Cello is a desktop coloring tool in development for hand-drawn 2D animation. It brings line repair, region filling and frame review into one workspace.

**[Download Alpha 0.1 for Windows x64 or Apple Silicon Macs](https://github.com/qwertyboy0325/cello/releases/tag/v0.1.0-alpha.1)**

The public preview includes five built-in frames. **Closing the window discards all edits.** Saving, importing and exporting are unavailable. Windows is unsigned and the Mac app is not notarized. The release page includes checksums and a short test guide.

The source code remains private. The public preview passed four desktop tests on each platform. The development notes below describe a newer internal build. Experimental guide painting, rectangle and freehand fills, paint extension and the Ctrl/Cmd+B alpha check are absent from the public preview.

## Internal development build

Use **Help → Copy build info** to include the package version, build label, OS and architecture in a bug report. Unnumbered builds show **Local build**. This menu action is available in development builds only.

The built-in five-frame scene, *Cloud Courier*, lets us test an artist’s workflow from the first fill to a correction several frames later.

- Pick a palette color or sample directly from the canvas.
- Use **Capture snapshot** in F9 to freeze a reference image. In F6, **Link current cel** follows edits and undo on the linked frame. With the light table enabled, Shift+Alt (Shift+Option on Mac) samples that frame while filling another frame. The internal build tracks each press and release separately, including a reference pick and a fill in a single frame.
- Fill enclosed regions, choose whether color lines act as boundaries, and close small horizontal or vertical gaps.
- Optionally paint the first adjacent pixel layer of the sample’s red guides while keeping them as fill boundaries. Enable **3 px straight (beta)** to reach the center of eligible three-pixel lines. The last side filled takes the center. Curves and intersections can still show part of the guide.
- Press **O** and drag a rectangle to fill transparent holes enclosed by paint or guides. For an irregular selection, enable **Freehand** in the tool options and release to close the outline. Holes touching the selection edge stay unchanged. One undo reverses the entire fill. The internal build checks a 16 MiB limit before allocating the initial selection mask. A separate 16 MiB limit covers temporary paint spans. Neither limit covers all working memory or retained history.
- Standard and color-line fills, extension previews and extension commits each check a 16 MiB allowance for boundary coordinates, row slots and row masks. If the operation exceeds this allowance, it stops without changing the artwork or losing redo. A separate 16 MiB allowance limits temporary paint spans in fragmented regions. These checks exclude queues, color-line boundary sets, tiles and allocator overhead. A rejected extension preview is checked again on release.
- Before a fill writes pixels, the internal desktop build separately checks a provisional 128 MiB allowance for new or copied tile data. Shared tiles may need a copy even when the fill removes them. Solid paint strokes have their own 128 MiB tile allowance. Paint and main-line strokes can cover up to 1,048,576 distinct pixels per stroke. These checks do not cap total memory or cover history replay.
- Press **U** and drag from paint into a transparent hole. The first connected hole previews the starting color during the drag. Release to commit. Escape cancels the drag.
- In the paint view, including during alpha checks, local paint edits refresh the changed rectangle in both the canvas and the frame preview. Guide edits still refresh the full frame.
- Toggle an alpha check with **Ctrl+B** or **Cmd+B**. Opaque white counts as painted. The check uses nearest-neighbor sampling for crisp mask edges. When it hides the light table overlay, the status bar identifies the linked frame. With F, P or E active, use Shift+Alt (Shift+Option on Mac) and click the canvas to sample that frame. While checking, pencil previews appear black and eraser previews keep visible guides intact. The eyedropper still samples the normal preview. Toggling the check leaves undo history unchanged.
- Switch between paint and main-line editing, then draw corrections with the pencil.
- Pan, zoom and move between frames using a vertical frame strip.
- Undo and redo edits independently on each frame.

## Paint workspace

The current alpha uses a dark, canvas-centered layout. Tools, fill settings and a light table sit on the left. Reference art, a color chart, a magnified pixel view, layers and frame previews sit on the right.

Press **Tab** to switch groups of ten colors, **Q** to switch editing planes, or **Enter** to hide the panels. Panels can be moved and restored from the Window menu.

## Internal build validation

The desktop prototype builds on macOS and Windows. The latest release-mode run passed 144 engine tests and 87 desktop tests on each platform. Automated coverage includes switching color groups with Tab and then changing planes with Q, compositing across tile boundaries, and retaining edit history after undoing and starting a new branch. Synthetic input tests cover sampling before and after wheel zoom, reopening a frozen reference, panning past the paper edge, rapid frame changes, tool selection and palette clicks in the same input batch as a fill. Middle-button panning cancels pending palette clicks to prevent accidental writes. The internal build checks Alt at press time for palette writes and rolls back RGB drags that leave their slider. In-memory tests verify that three fill operations leave pixels and history unchanged when the history budget falls one byte short. Main-line preview tests cover all 256 alpha values over white. Interactive checks on macOS covered filling, sampling, switching planes and frames, and using the undo and redo controls. Windows interaction testing is still pending.

The internal build now asks before closing a session with edits, redo history or palette changes. Synthetic window events verified that repeated close requests and held keys cannot confirm discard. Native window controls still need testing. These changes are not in the published alpha.1 download.

The internal editor now records only changed main-line pixels for undo and updates the affected region of the canvas. Pencil and eraser previews preserve visible guides. The revised brush rasterizer matched the previous pixel coverage in 170 synthetic cases across five brush radii.

A test-only history experiment checks that compact enclosure edits reproduce the same pixels and changed bounds across undo, redo and branching. Desktop builds still use the original in-memory history format.

## Current limitations

The prototype works with the built-in scene only. Changes live in memory and disappear on exit. File import and export, crash recovery, color-managed display, tablet pressure and editable PaintMan TGA interchange remain unverified or unavailable.

## Next milestones

- Check the Windows editing workflow and tablet input.
- Test larger scenes and measure the time from input to visible updates.
- Validate file interchange and recovery with authorized test material.
