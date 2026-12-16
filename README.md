# Windows Image Sorter

Creates a multi-tiled interface that links to different folders throughout your filesystem or even network drives. Instead of digging through Explorer windows, you drag images (and videos/audio) onto a folder tile, or onto a folder tree, and they're filed there in the background.

**Current version:** 3.5.0 · single file (`image-sorter.py`) · Python + PySide6 only

## Run it

Needs Python 3.10+.

```
py -3.12 -m pip install PySide6
py -3.12 image-sorter.py
```

(`python -m pip install PySide6` and `python image-sorter.py` work too if `python` points at a recent install.)

Settings and the activity log live in `%APPDATA%\ImageSorter\`.

## Two ways to work

Switch with the toolbar buttons or **Ctrl+I**.

### Original Mode: the tile dashboard
- Drag files or whole folders from Explorer onto folder tiles to **move** or **copy** them (toggle with Ctrl+M). Name collisions are auto-renamed.
- **Adding a folder imports its whole subfolder tree.** It becomes a group mirroring every subfolder, so you can double-click into it to reach anything below.
- Every tile shows a **random image from inside that folder**, re-picked each time you open a level. A folder holding only subfolders borrows a picture from them.
- Nested groups, favorites, multi-select (Ctrl+click), and network-drive scan roots that auto-map folder trees on launch.
- Unreachable network drives turn red and block drops with a clear message.

### Interactive Mode: one image at a time
- **Left:** the images *and videos* sitting in your source folders (Desktop and Downloads by default), shown large. Step through them with the arrow keys, the mouse wheel, or Prev/Next.
- **Videos** play right in the viewer (muted and looping, with Play/Pause, mute and a time readout). Click the video or press Space to pause. A filter switches between Images & videos, Images only, Videos only, or All media, which adds audio files such as `.wav` and `.mp3`.
- **Right:** every destination folder and its subfolders as a tree, with a filter box. Hovering over a collapsed folder while dragging opens it.
- **New folder:** select a folder in the tree and click **New folder**, or right-click it and choose **New subfolder here…**. The subfolder is created on disk right away and selected, ready to drop onto. Names Windows doesn't allow are caught first.
- Drag the big image onto a folder and it's filed. The next image appears automatically.
- **Single / Multiple toggle:** show a grid of tiles: **9 by default (3×3)**, or pick 6, 12 or 16. Video tiles show a frame and their length. Click to select, **Ctrl+click** or Shift+click to select several, then drag them onto a folder together.
- **Delete** (red trashcan button or the Delete key) sends the image to the Recycle Bin and moves on. Deleting several images always asks first.
- Previews JPEG, PNG, GIF (animated), WebP, BMP, TIFF, SVG and camera RAW (via the embedded preview). HEIC, AVIF and JXL show a placeholder card but can still be dragged.
- Recognizes 40+ video types (MP4, MOV, MKV, WebM, AVI, WMV, FLV, MPG, TS/M2TS, 3GP, OGV, VOB, ASF, DivX, RM/RMVB, MXF, …). Previews come from Qt Multimedia's FFmpeg engine, covering H.264, HEVC, VP8, VP9, MPEG-1/2/4, Xvid, WMV, H.263, Theora, ProRes, Motion JPEG, Sorenson, DNxHD, RealVideo, and AV1 where your PC can decode it. Anything that can't be previewed still files normally.

Both modes use the same transfer engine: background copy/move with progress, **Ctrl+Z undo**, and a persistent activity log.
