# Cello

Cello is a desktop coloring tool in development for hand-drawn 2D animation. It brings line repair, region filling and frame review into one workspace.

**[Download 0.1.0-alpha.2 · Build 2 for Windows x64 or Apple Silicon Macs](https://github.com/qwertyboy0325/cello/releases/tag/v0.1.0-alpha.2)**

**Closing the app or a crash discards all edits.** Use this preview for short trials only. No saving, import, export or recovery. Windows is unsigned and the Mac app is not notarized. Keep OS protections enabled. The release includes checksums and a guide in Traditional Chinese, English and Japanese. Source code remains private.

## Try two blank cels

Choose **File → A006**, press **Q** to draw main lines and make a closed shape. Press **Q** again, choose a color with **1–0** and click inside. In the light table panel, select **Link current cel**, enable **Light table** and switch to **A007** to draw with A006 as a reference. Use comma and period to change cels. The first five cels contain the original sample.

Use **Help → Copy build info** to include the package version, build label, OS and architecture in a bug report. Unnumbered builds show **Local build**.

The built-in five-frame scene, *Cloud Courier*, lets us test an artist’s workflow from the first fill to a correction several frames later.

- Pick a palette color or sample directly from the canvas.
- Use **Capture snapshot** in F9 to freeze a reference image. In F6, **Link current cel** follows edits and undo on the linked frame. With the light table enabled, Shift+Alt (Shift+Option on Mac) samples that frame while filling another frame. The preview tracks each press and release separately, including a reference pick and a fill in a single frame.
- Fill enclosed regions, choose whether color lines act as boundaries, and close small horizontal or vertical gaps.
- Optionally paint the first adjacent pixel layer of the sample’s red guides while keeping them as fill boundaries. Enable **3 px straight (beta)** to reach the center of eligible three-pixel lines. The last side filled takes the center. Curves and intersections can still show part of the guide.
- Press **O** and drag a rectangle to fill transparent holes enclosed by paint or guides. For an irregular selection, enable **Freehand** in the tool options and release to close the outline. Holes touching the selection edge stay unchanged. One undo reverses the entire fill. The preview checks a 16 MiB limit before allocating the initial selection mask. A separate 16 MiB limit covers temporary paint spans. Neither limit covers all working memory or retained history.
- Standard and color-line fills, extension previews and extension commits each check a 16 MiB allowance for boundary coordinates, row slots and row masks. If the operation exceeds this allowance, it stops without changing the artwork or losing redo. A separate 16 MiB allowance limits temporary paint spans in fragmented regions. These checks exclude queues, color-line boundary sets, tiles and allocator overhead. A rejected extension preview is checked again on release.
- Before a fill writes pixels, the preview separately checks a provisional 128 MiB allowance for new or copied tile data. Shared tiles may need a copy even when the fill removes them. Solid paint strokes have their own 128 MiB tile allowance. Paint and main-line strokes can cover up to 1,048,576 distinct pixels per stroke. These checks do not cap total memory or cover history replay.
- Press **U** and drag from paint into a transparent hole. The first connected hole previews the starting color during the drag. Release to commit. Escape cancels the drag.
- In the paint view, including during alpha checks, local paint edits refresh the changed rectangle in both the canvas and the frame preview. Guide edits still refresh the full frame.
- Toggle an alpha check with **Ctrl+B** or **Cmd+B**. Opaque white counts as painted. The check uses nearest-neighbor sampling for crisp mask edges. When it hides the light table overlay, the status bar identifies the linked frame. With F, P or E active, use Shift+Alt (Shift+Option on Mac) and click the canvas to sample that frame. While checking, pencil previews appear black and eraser previews keep visible guides intact. The eyedropper still samples the normal preview. Toggling the check leaves undo history unchanged.
- Switch between paint and main-line editing, then draw corrections with the pencil.
- Pan, zoom and move between frames using a vertical frame strip.
- Undo and redo edits independently on each frame. The Color chart menu also lets you undo the last palette overwrite separately.

## Paint workspace

The current alpha uses a dark, canvas-centered layout. Tools, fill settings and a light table sit on the left. Reference art, a color chart, a magnified pixel view, layers and frame previews sit on the right.

Press **Tab** to switch groups of ten colors, **Q** to switch editing planes, or **Enter** to hide the panels. Panels can be moved and restored from the Window menu.

## Preview validation

The desktop prototype builds on macOS and Windows. The latest release-mode run passed 256 automated tests (20 skipped) on each platform. Automated coverage includes switching color groups with Tab and then changing planes with Q, compositing across tile boundaries, and retaining edit history after undoing and starting a new branch. Synthetic input tests cover sampling before and after wheel zoom, reopening a frozen reference, panning past the paper edge, rapid frame changes, tool selection and palette clicks in the same input batch as a fill. Middle-button panning cancels pending palette clicks to prevent accidental writes. The preview checks Alt at press time for palette writes and rolls back RGB drags that leave their slider. In-memory tests verify that three fill operations leave pixels and history unchanged when the history budget falls one byte short. Main-line preview tests cover all 256 alpha values over white. Earlier interactive checks on macOS covered filling, sampling, switching planes and frames, and using the undo and redo controls. Windows interaction testing is still pending.

The preview now asks before closing a session with edits, redo history or palette changes. Synthetic window events verified that repeated close requests and held keys cannot confirm discard. Native window controls still need testing.

The editor now records only changed main-line pixels for undo and updates the affected region of the canvas. Pencil and eraser previews preserve visible guides. The revised brush rasterizer matched the previous pixel coverage in 170 synthetic cases across five brush radii.

A test-only history experiment checks that compact enclosure edits reproduce the same pixels and changed bounds across undo, redo and branching. Desktop builds still use the original in-memory history format.

## Current limitations

The prototype works with five sample cels and two blank cels. Changes live in memory and disappear on exit. File import and export, crash recovery, color-managed display, tablet pressure and editable PaintMan TGA interchange remain unverified or unavailable.

## Next milestones

- Check the Windows editing workflow and tablet input.
- Test larger scenes and measure the time from input to visible updates.
- Validate file interchange and recovery with authorized test material.
