# Changelog

All notable changes to 3D Viewer. Each version is also on the [Releases](https://github.com/VincentFlagg/3DViewer/releases) page and as a Docker tag: `ghcr.io/vincentflagg/3dviewer:<version>`.

## 4.6.1 (2026-12-31)

### Updated
- **E-mail notifications** use nodemailer 11, which no longer repairs malformed addresses. Write the **From** and **To** addresses in full (for example `3D Viewer <me@example.com>`). If **From** is empty, the SMTP user is used as the sender, so with an SMTP login that is not an e-mail address (an API key, for example), fill in **From**. Use **Send a test** in Admin → Notifications to check.
- The 3D library (three.js 0.188), the thumbnail renderer (puppeteer-core 26.3), MQTT, FTP and other libraries.

## 4.6.0 (2026-12-14)

### New
- **Materials and textures on or off.** For a model with colours or textures of its own (3MF, OBJ with MTL, GLB/glTF, FBX, STEP…), **Colours** in the viewer's bottom toolbar switches them off (the whole model in the plain model colour) and back on. With 2 or more materials, the viewer panel lists them under **Materials**, each with its colour (or a bit of its texture), its name and a tick box to show or hide the parts that use it; **Show all** brings them back. *Added at a user's request, to look at one part of a model at a time, or at its shape without the colours.*

## 4.5.4 (2026-12-14)

### Fixed
- **Big empty space on phones after opening a PDF.** After a PDF had been opened and the back button pressed, a folder could show a screen-high empty space above its models until the page was reloaded. The PDF viewer's own styles were changing the app's sidebar; they now apply only inside the PDF pop-up. *This fix was made because, on a phone, going back from a PDF left the folder looking empty (a black screen with the models pushed far down), and only a reload brought it back.*
- **The back button closes an open PDF** and stays in the folder or model, as phones expect, instead of going to the previous folder with the PDF still on top.
- Closing a PDF opened from a model no longer lets the page behind the 3D viewer scroll.

## 4.5.3 (2026-12-13)

### New
- **PDF manuals and instructions.** PDFs in a model's folder (or in its `docs`, `instructions`, `manual` or `guide` sub-folder) are listed under **Documents** in the folder's info panel and in the model's panel, and open in a pop-up viewer with pages, zoom, search and download, also on phones. *This update was created because sometimes, when searching for the instructions of a model, we need to go directly to the folder to open the PDF instructions. This way, we don't need to open the folder or fish for it.*

## 4.5.2 (2026-12-08)

### New
- **Version and updates** (Admin → Support & ideas): the version this server runs and the newest release, with **What's new**, **How to update** and **Check now**. Once a day the server asks GitHub for the newest release (nothing about your server is sent); untick **Check for updates** to stop it, or set `DISABLE_UPDATE_CHECK=true`.
- **Update available**: when a newer release is out, the admin sees a small tab under the top bar, and a notification can be sent (Admin → Notifications → *a new version of 3D Viewer is out*). Only published releases count, not rebuilds of `:latest`.
- **The version at the bottom of the sidebar**, for the people you choose in Admin → Support & ideas (by default the admin and signed-in accounts).
- `:latest` images now carry a version number too, for example `4.5.2+3 (abc1234)` for a build made 3 changes after 4.5.2.

### Updated
- The thumbnail renderer (puppeteer-core 26), and the e-mail and MQTT libraries.

## 4.5.1 (2026-12-03)

### Fixed
- **GLB and glTF models are shown at their real size.** These files are in metres, and were shown as if in millimetres: a 70 mm part showed as 0.07 mm. They are now converted (a model more than 5 units across is still taken as millimetres, as some programs write them).
- **3MF files in inches, centimetres or metres** are shown at their real size, and FBX files use the unit they state.

### New
- **Admin → Viewer defaults → Model files without units are in**: the unit of STL, OBJ, PLY and other files that do not state one. **Auto** (the default) takes millimetres, or metres for a model under 1 unit across.
- **Show sizes in** (Admin → Viewer defaults) now has centimetres and metres too.
- The info panel says when a model was scaled from another unit (**Units**: *File in metres*).

## 4.5.0 (2026-11-16)

### New
- **Place parts** (Prepare for print): after a cut, click a part and lay it flat on its cut face, lay it on any face you click, tip or turn it by quarter turns, spin it, or drag it on the plate. **Lay all parts flat** does every part at once and packs them on the plate, ready to export.

## 4.4.0 (2026-11-16)

### New
- **Cut along a seam** (Prepare for print → Split → Along a seam): click a sharp edge or a groove and the seam follows it around the model, or draw the line point by point. The model is cut along it with a smooth surface inside, and joined with the same pegs as a straight cut.
- **Save painting** (Paint, admin): keeps a painting with its model, so it shows for everyone who opens it.

### Changed
- **One part per colour** exports are about three times lighter, and made about four times faster.

## 4.3.0 (2026-11-14)

### New
- **Paint** (Prepare for print): paint a model in up to 8 filament colours with a **brush**, **fill an area** up to its edges, or paint **by height**; **refine the mesh** for finer borders. Export the colours for **Bambu Studio / OrcaSlicer**, **PrusaSlicer**, other slicers (coloured 3MF), or as one solid part per colour.
- **Hollow** (Prepare for print): hollow a model for resin printing, with the wall thickness you choose, **drain holes** at the lowest points or where you click, and an optional **inner lattice**. Shows the resin saved.
- **Arrange** (Prepare for print): copies of a model packed on the printer's plate. **Arrange…** in the selection bar puts several models (and copies of each) on one plate.

## 4.2.0 (2026-11-14)

### New
- **Supports** (Prepare for print): **tree** or **straight** supports under the overhangs, with the touch point size and density you choose. See how much plastic they take, and export them with the model as their own part.
- **Split** (Prepare for print): cut a model wherever you like, or **cut to fit the printer** automatically, and join the parts with **round pegs**, **keyed pegs** (fit one way only) or **dowel holes** with loose dowels, with a 0.1–0.4 mm gap.
- **Export** can include the supports, and save split parts as one 3MF with separate parts, or one file per part in a .zip.

## 4.1.0 (2026-11-14)

### New
- **Prepare for print** in the viewer (for everyone; download with Tools → Export, or Save a copy here as the admin):
  - **Best orientation**: the three best positions to print in, each with its supports (grams), height and a rough print time; click one to use it.
  - **Scale to fit**: the largest size that fits the chosen printer, with 5 % to spare, ready for the export.
  - **Simplify**: fewer triangles (10–90 %, 50 % by default), for lighter files that slice faster.
  - **Add text**: raised or engraved text, in four fonts, placed by clicking the model.

### Fixed
- After an update, the gallery could stay blank in a browser that had opened 3D Viewer before, until its cache was cleared.

## 4.0.1 (2026-10-26)

### Changed
- **Admin page in tabs**: the settings are grouped into Library, Accounts, Printing, Viewer, Thumbnails, Notifications, Backup and Support & ideas, one at a time, instead of one long page. On a phone the tabs are a row at the top. `/admin#printing` (and so on) opens a tab directly, and the arrow keys move between tabs.
- Tidier forms on the Admin page: all fields look alike and fit narrow screens.

### Security
- Updated body-parser, multer and zod to fix three denial-of-service issues (oversized or unusual requests could tie up the server).

## 4.0.0 (2026-10-25)

### New
- **Send to printer**: send sliced files (G-code, .bgcode, sliced 3MF) to Klipper/Moonraker, Creality (with Moonraker), OctoPrint, PrusaLink and Bambu Lab (LAN mode) printers, and start them right away. Printers are added in **Admin → Printers**.
- **To print**: a shared list of models to print next, with copies, material and a note; reorder it, tick off printed copies (they go into your print log) and send from it. The admin chooses which accounts **Can print**.
- **3MF plates and colours**: Bambu Studio, OrcaSlicer and PrusaSlicer projects show their plates (one at a time or all) and filament colours.
- **Similar models**: the viewer lists models of the whole library that look like the open one, by shape (worked out in the background).
- **Notifications** by Telegram, Discord, e-mail, ntfy or Gotify: new models, finished imports, opened share links and failed backups.
- **Statistics** page for signed-in accounts: models, size, added, opened and printed per month, by type and library, largest and most used.
- **Edit many models at once**: series, description, licence and tags of a selection. Models can carry a **licence**.
- **Languages**: English and Spanish, chosen from the browser or with the globe button. Corrections and new languages are welcome as GitHub issues.
- **Automatic backups** into a folder every day or week, keeping as many as you choose.
- **API tokens** (read-only or full access) for scripts and **Home Assistant**, with `/api/stats/summary`.
- **Single sign-on** with any OpenID Connect provider (Authelia, Authentik, Keycloak…), next to user names and passwords.
- **Two-factor sign-in** with an authenticator app and recovery codes; the admin can require it for every account.

### Changed
- **Lighter on the CPU, GPU and memory**: the 3D view only draws while something moves and sleeps otherwise; card pictures load as you scroll to them instead of all at once; the browser gives back its thumbnail-drawing memory when idle; the server's renderer replaces its pages every 50 models to free memory, and starts Chromium without background services it does not need.

## 3.2.0 (2026-10-24)

### New
- **Install as an app**: **Install app** at the top installs 3D Viewer on a computer, phone or tablet, with its own icon and window. Where the browser cannot install it from the page (iPhone, or plain http on Chrome/Edge/Android), the button explains how.
- **App icon**: a shaded 3D cube or a flat 2D one, chosen in **Admin → Install as an app**; the browser tab, the logo and the supporter screen use it too.

## 3.1.1 (2026-10-23)

### New
- **Ideas and bug reports** card on the Admin page, with links to suggest or vote on ideas, request a feature or report a bug on the public GitHub page.

## 3.1.0 (2026-10-23)

### New
- **Export** (viewer → Tools): download the model as STL, 3MF or OBJ, standing on the bed as shown, scaled by % or to a height in mm. **Repair** closes holes, turns flipped faces and removes empty or doubled faces. Admins can save the result as a copy next to the original.
- **Lay flat on a face** and **Auto-orient for printing** (viewer → Orientation): click the face to print on, or let it find the position with the fewest supports.
- **View in AR** on phones and tablets: the model at its real size on your table (AR Quick Look on iPhone and iPad, Scene Viewer on Android).
- **Share links**: a link to a model or a folder for 1, 7 or 30 days or until removed. Anyone with it can view and download only that, also on a private server. Listed and removable in the dialog and in Admin → Share links.
- **Import from link**: paste a Printables, Thingiverse or MakerWorld page, or a link to a file, and it is downloaded into the open folder with its pictures and description. Thingiverse needs an app token (Admin → Import from link).
- **Compare**: **Compare with…** in the viewer picks the second model from the folder or by search, and **Overlay** shows the two models on top of each other in two colours.

## 3.0.2 (2026-10-18)

### Changed
- **Search:** a matching folder shows its folder picture, or without one a 2×2 collage of the models in it (its own models first, then those in its sub-folders), instead of a plain folder icon.

## 3.0.1 (2026-10-17)

### Changed
- **Search** looks through the open folder and all its sub-folders (the whole library at the top level), not only the folder you are in. It matches file names, folder names, display names, descriptions, series names and your own tags. Results show as one list with the folder each model is in, matching folders first; a click opens the model in its folder.

## 3.0.0 (2026-10-13)

### New
- **Wall thickness**: the whole model coloured by wall thickness (red below a thickness you choose, 0.8 mm by default, then orange, yellow, green and blue), with the thinnest spots labelled. Runs in the background with progress.
- **Overhangs**: faces that will need supports shown in red, with an adjustable overhang angle and how much of the surface needs supports.
- **Mesh check**: open edges, non-manifold edges and flipped faces, highlighted and counted, with the number of separate parts.
- **Weight & cost**: volume, plastic used, weight, filament length and cost for PLA, PETG, ABS, ASA, TPU, Nylon, PC, PLA-CF and resin, with infill, wall count and 1.75 / 2.85 mm filament. Prices per kg and the currency are set in **Admin → Print cost**; each person can override a price.
- **Measure**: **Circle** through three points (radius, diameter, centre) and **Angle** (three points), next to **Distance**, which now shows ΔX, ΔY and ΔZ.
- **Cross-section**: type the exact cut height (or distance from the left side or front); the cut face is hatched.

### Fixed
- The cross-section's red cut face was hidden behind the model's own inside faces; it shows again.

## 2.1.7 (2026-10-12)

### New
- **Folder picture: Fill or Fit whole picture.** Fill (the default) crops the picture to the 4:3 card with the frame, as before. **Fit whole picture** keeps the whole picture, shrunk to fit the card, and fills the empty sides with **Black** or **White** borders. The switch is in the dialog and in the full-size preview, and the previews show the card exactly as it will be saved. GIFs keep Fill, as they are saved as they are.

## 2.1.6 (2026-10-12)

### New
- **Folder picture** full-size preview: **Fit to screen** and **Actual size**. Fit to screen (the default) enlarges small pictures and model thumbnails and shrinks big ones so the whole picture fills the screen. Actual size shows it at 100 %, starting at the frame; scroll, or drag beside the frame, to look around. The choice stays while you step through the pictures.

## 2.1.5 (2026-10-12)

### New
- **Folder picture** full-size preview: **arrows** (and the ← → keys, or a swipe on phones) step through the folder's pictures and model thumbnails.
- The **4:3 frame** can be edited: drag it to choose the part that is saved, drag its corners to make it bigger or smaller (it stays 4:3). **Reset frame** centres it again. Each picture keeps its frame while you step through them, and the small preview shows it. GIFs keep a fixed frame, as they are saved as they are.

## 2.1.4 (2026-10-12)

### New
- **Folder picture** full-size preview: **View full size**, or a click on the preview, shows the whole picture with a frame on the 4:3 part the folder card keeps. **X**, Esc or a click beside the picture closes it; **Use this picture** saves it from there.

## 2.1.3 (2026-10-12)

### Changed
- **Folder picture** previews your choice before saving it. Clicking a picture or model thumbnail, or uploading a picture, shows it in the dialog cropped to 4:3 as the folder card will show it; **Use this picture** saves it, **Cancel** (or Esc) goes back.

## 2.1.2 (2026-10-12)

### Fixed
- Dockhand's release-notes icon opened the releases of a private repository. The image now carries Dockhand's `dockhand.changelog.url` label, so the icon opens the [3D Viewer releases](https://github.com/VincentFlagg/3DViewer/releases).

## 2.1.1 (2026-10-12)

### Fixed
- Unpacking an archive whose name ends in a dot before the extension (for example `Iron Giant..7z`) failed on network shares with "ENOTDIR: not a directory". Names of new folders and files no longer end in a dot or a space, which Windows and SMB shares cannot store: the folder is now called `Iron Giant`.

## 2.1.0 (2026-10-12)

### New
- **RAR, 7z, TAR and compressed files** are unpacked like zips: on upload, with **Unpack** on their card, from the selection bar and with **Admin → Libraries → Unpack archives**. RAR4/RAR5, split RAR and 7z archives, `.tar`, `.tar.gz`, `.tar.xz`, `.tar.bz2`, and single files like `model.stl.gz`.
- **Archives with a password** (RAR, 7z and zip): **Unpack** asks for the password. It is not kept.

### Changed
- Admin → Limits: **Largest unpacked archive** (was "Largest unpacked .zip"), for every kind of archive.

## 2.0.1 (2026-10-11)

### New
- **Snapping for Measure**: points snap to corners, borders, the middle of a border, the centre of a flat face, the centre of the model or of its base, or nowhere. **Auto** (the default) picks a corner, the middle of a border or a border, whichever is close. A ring shows where a click will land.
- **Open in Creality Print** (version 6 or later).

## 2.0.0 (2026-10-11)

### New
- **Accounts**: the admin adds accounts on the Admin page; people sign in on the main page (person button at the top). Accounts can look and download; only the admin changes the library. Each account can change its own password.
- **Private server**: Admin → Accounts → Private shows the libraries only to signed-in accounts and the admin.
- **Favourites, tags and a print log** for each account (and the admin): ☆ Favourite and tags under **Mine** in the viewer, and **+ Add a print** with date, filament, notes and a photo. The sidebar lists My favourites, My prints and each tag across all libraries; **Show** filters a folder by them.
- **Recently added**: the newest models of all libraries, in the sidebar.
- **Compare**: select two models and click **Compare** to see them side by side at the same scale.
- **Print bed**: a printer's build volume around the model (many Bambu Lab, Prusa, Creality, Elegoo, Anycubic, Voron and resin printers, or a custom size), and whether the model fits.
- **New formats**: STEP and IGES (CAD, with their colours), 3DS, COLLADA (.dae) and USD (.usdz, .usd, .usda, .usdc). STEP files can also be opened in the slicer.
- **Scan schedule** (Admin → Thumbnails): look through the libraries for new files every 1, 3, 6 or 12 hours, or once a day at a set time.
- **Duplicates** (Admin): finds models stored more than once, in any folder or library, and sends the extra copies to the trash.
- **Backup** (Admin): one file with all settings, accounts and their marks, and restore from it.

## 1.8.6 (2026-10-11)

### New
- **Measure** in the viewer: click two points on the model for the distance between them (and its width, depth and height parts).
- **Cross-section** in the viewer: cut through the model across its height, width or depth with a slider; the cut face shows in red.
- **Screenshot** of the viewer: WebP (smallest file, the default), JPG or PNG.
- **Open in slicer**: opens STL, 3MF, OBJ and PLY files in Bambu Studio, OrcaSlicer, PrusaSlicer or UltiMaker Cura.
- **Sort by** name, date, size or type, and **Show** folders only, models only, models without a thumbnail or one file type.
- **Admin → Storage**: space used by thumbnails, previews and the trash, and the free space of the cache, the data folder and each library, with a warning when one is almost full.

### Fixed
- A cache folder (`CACHE_DIR`) that runs out of space or quota ("Unknown system error -122") no longer fills the log with one line per file or stops thumbnails. Moving stops at the first file that does not fit, and the files left behind are still used from the data folder. While the cache is full, new thumbnails go to the data folder and previews are skipped, and a thumbnail is saved even when its preview cannot be. The start-up checklist shows the cache's free space.

## 1.8.5 (2026-10-07)

### New
- **Blender files in 3D**: `.blend` files are now shown as models, with a thumbnail. 3D Viewer reads the meshes stored in the file (Blender 2.8 to 4.x, also compressed): the objects of the scene with their material colours or packed base colour textures, copies made by particle systems (trees, grass) and instanced collections. A colour ramp in a material (leaves by season) gives each copy its own colour. Modifiers, geometry nodes, curves and text are not shown; a file without a mesh shows the preview picture Blender saved in it.

### Changed
- Blender files are no longer listed with ZBrush and 123D Catch files: the Admin switch is back to **Show ZBrush and 123D Catch files**.

## 1.8.0 (2026-10-07)

### New
- **Blender files (.blend)** are listed in the gallery with the preview picture Blender saves inside them (also from compressed files), or a Blender icon when there is none. Download, select, move and delete them like models; there is no 3D view. The Admin switch is now **Show ZBrush, 123D Catch and Blender files**.

## 1.7.2 (2026-10-06)

### Changed
- The folder title, its tools (Select, Picture, Rename, Add info, card size, Grid/List) and the upload/unzip progress bar stay pinned under the top bar while you scroll.

## 1.7.1 (2026-10-06)

### New
- **Thumbnails with the sun**: **Use this view** with the sun lamp on saves its direction and shadows too, and the thumbnail is rendered with them. **Front view** goes back to the front with even light.

### Fixed
- A thumbnail that was being rendered while its orientation or view was saved could be kept with the old setting. It is now rendered again.

## 1.7.0 (2026-10-06)

### New
- **Sun lamp** in the viewer (**Light → Sun lamp**): one strong light with shadows on the model and the floor. **Front**, **Left**, **Right**, **Back**, **Top**, or any direction with **Around** and **Height**. Remembered in your browser.
- **Use this view** (admin): turn the view to any angle and use it for the model's thumbnail; the model also opens from it. **Front view** goes back.
- **Unpack several zips**: select zips and click **Unpack** in the selection bar; they are unpacked one after another.

### Fixed
- **One zip at a time**: clicking **Unpack** twice (or two admins at once) could unpack the same zip twice. Now only one zip is unpacked at a time; the others wait.
- The tick box of a selected card was hidden behind its picture.

## 1.6.0 (2026-10-03)

### New
- **Rename folders** (admin): the pencil button on a folder card, or **Rename** above the grid for the current folder. Models inside keep their notes, orientation, thumbnails and previews.
- **New folder in Move to…**: create a folder where you are in the picker (in any library) and move into it in one go.
- **Folder cards show what they hold**, sub-folders included: for example **12 folders · 10 models · 35 files**. The counts are worked out in the background and remembered, so big libraries still open fast.

## 1.5.0 (2026-10-01)

### New
- **Unpack zips already in a library**: a zip with 3D models inside shows as a card with **Unpack** (admin). It is unpacked like an uploaded zip, into a new folder named after it, and the zip goes to the trash. **Admin → Libraries → Unpack zips** unpacks every zip with models in a library, sub-folders included. Zips without models are left alone and not shown.
- **123D Catch projects (.3dp)** are listed like ZBrush files, with a 123D Catch icon (download, move, delete; no 3D preview). The Admin switch is now **Show ZBrush and 123D Catch files**.
- **Folders can be selected**: folder cards have a tick box in select mode, and **Select all** includes them. **Download** zips a whole folder with everything in it (no size limit); **Move to…** and **Delete** (to the trash) work on folders too.

## 1.4.4 (2026-10-01)

### New
- **Admin → Viewer defaults → Show ZBrush files (.ztl, .zpr) in the gallery**: on by default; untick it to hide them.

## 1.4.3 (2026-10-01)

### New
- **ZBrush files (.ztl, .zpr)** are listed in the gallery with a ZBrush icon (no 3D preview: the format is not published). Click to download; select, move and delete them like models.

## 1.4.2 (2026-10-01)

### Changed
- **Labelled dimensions** in the viewer panel: W (width, left to right) × D (depth, front to back) × H (height, bottom to top), as the model stands in the viewer. The height is always the last number, also with Z-up turned off.

## 1.4.1 (2026-10-01)

### Changed
- **G-code looks like the print**: toolpaths are drawn as solid, shaded strands with the width and height of each printed line, instead of thin lines whose colours blended together. Thumbnails of G-code without a saved picture use the same look.
- New in the viewer panel for G-code: **Solid** / **Lines** (very large files open as lines), **By feature** / **One colour**, and a tick box per feature to hide it (all shown when a file opens). Solid/Lines and the colour choice are remembered in the browser.

## 1.4.0 (2026-10-01)

### New
- **Select several models**: **Select** above the grid (or Ctrl/Cmd+click a card), click to pick, Shift+click for a range, **Select all**. A bar at the bottom shows the count and size.
- **Download several files as one .zip** (for everyone). OBJ and GLTF models bring their `.mtl`, textures and `.bin` files. The zip is streamed, so big selections work. One plain file downloads as it is.
- **Move between libraries**: drag onto another library in the sidebar (listed while dragging), or use **Move to…** (folder cards, viewer, selection bar) with a library and folder picker. Moves to another disk or share are copied, then deleted, with a progress bar. Notes, orientation and thumbnails go along. You are asked before replacing a file with the same name.
- **Trash**: deleted files and folders (folders with everything in them, too) go to a hidden `.3dviewer-trash` folder in their library. **Admin → Trash** restores them where they were or deletes them for good. Items are kept 30 days by default (Admin setting; 0 = until emptied).
- **G-code (.gcode) and Prusa binary G-code (.bgcode)**: toolpaths coloured by feature with a legend, a layer slider, travel moves on request, and print time, filament, layer height and slicer in the panel. Thumbnails use the preview picture saved by the slicer.

### Changed
- Deleting a non-empty folder is now possible (it goes to the trash). Deleting asks for confirmation and says how long the item can be restored.

## 1.3.0 (2026-10-01)

### New
- **Thumbnails and previews on another disk**: set `CACHE_DIR` and add a volume for it in `docker-compose.yml`. At the next start the existing thumbnails and previews are moved there, so nothing is rendered again. The Admin page shows where they are stored, and the start-up checklist warns when the folder is not on a volume.

### Fixed
- **Lychee scenes saved by older Lychee versions** (3.5.1 and before) no longer fail with "byte length of Uint32Array should be a multiple of 4". Their models open turned and placed as in Lychee, with their supports.

## 1.2.0 (2026-10-01)

### New
- **Size limits on the Admin page** (Admin → Limits): the largest file to upload, the largest unpacked .zip and the largest model to make a thumbnail for, in MB with the size in GB next to it. Changes apply at once, without a restart.
- `MAX_UPLOAD_MB`, `MAX_UNZIP_MB` and `MAX_RENDER_MB` in docker-compose still work and win over the Admin page, where they show locked.
- The startup log lists the limits in use; the README explains them under *Size limits*.

## 1.1.1 (2026-10-01)

### New
- **Lychee Slicer scenes (`.lys`)**: supported resin prints open with all their models placed as in Lychee, and their supports rebuilt as light-grey struts, pads and braces. A **Supports** button in the viewer hides them; thumbnails show the supported scene.
- Scenes whose models are not saved in the file (Lychee's own sample models) show Lychee's preview picture, as the thumbnail and in the viewer, with a note.
- The README shows a library overview with folder pictures.

## 1.1.0 (2026-09-30)

### New
- **Upload folders**: drag folders onto the page, or use **Upload → Upload a folder…**. The folder structure is kept. Big uploads are sent in parts with one progress bar.
- **Thumbnails rendered at the same time**: Admin → Thumbnails & previews, 1 to 4. More helps with a GPU, many CPU cores or libraries on network shares.
- **Folder pictures are resized** to the size a folder card uses: cropped to 4:3 and scaled down to 800 × 600 (saved as `cover.webp`).
- **App log**: a logo and a checklist of every service at each start, then one dated line per event (uploads, moves, deletes, library and settings changes, sign-ins, thumbnails, errors with their reason). See *Logs and troubleshooting* in the README.
- **Buy Me a Coffee**: a second way to donate, on the splash, next to the corner reminder and in Admin. Write "3D Viewer" in the coffee message to get a supporter key by email.
- **Textured OBJ models**: textures from the `.mtl` file now show in thumbnails, previews and the viewer.

### Changed
- The daily splash shows for 10 seconds, and a small supporter reminder stays in the bottom-right corner until a key is activated.
- Node 24 LTS base image, rebuilt every week with the latest security fixes.

### Fixed
- Dropping a folder failed with "Upload failed (network error)".
- Uploads that took longer than 5 minutes were cut off.
- A texture picture of an OBJ model was used as its cover, and textured models could show black.

## 1.0.0 (2026-09-28)

First public release.
