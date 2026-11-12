# XLibre on WindowServer: plan

**XLibre.app** runs X11 programs on NextBSD's WindowServer, the way XQuartz does on macOS. You open it, and it starts a rootless X server and an xterm. Each X window appears as its own window with a NextBSD title bar, and other X programs can be started from the xterm or from the app's Applications menu. Nothing changes for the existing Xorg, which stays as the full-screen X server for X sessions.

Epic: [E37 XLibre on WindowServer](https://github.com/nextbsd/nextbsd/issues/625) (nextbsd/nextbsd#625). Replaces the parked nextbsd/nextbsd-xlibre#14.

This plan is based on four audits, done on 2026-11-11:

- **prior art:** XQuartz, Xwayland and XWin;
- **what WindowServer can and can't do** for an X server;
- **window management, menus and the clipboard;**
- **build and packaging.**

They read the code of XLibre 25.1.11 (the version nextbsd-xlibre pins, SHA-256 checked), freedesktop xwayland-24.1.6, apps-windowserver, the `nextbsd` backend in libs-back, apps-dock, apps-loginwindow and this repo.

## How it fits together

Three kinds of process, the same split as XQuartz:

| Process | What it is | Talks to |
|---|---|---|
| **XLibre.app** | A GNUstep app on WindowServer (the `nextbsd` backend). It holds the app menu, the X window manager that draws title bars, and the clipboard bridge. Built from this repo's existing window manager code. | WindowServer (its own windows and menus), the X server over XCB, gpbs |
| **`Xnextbsd`** | A new XLibre X server, started by XLibre.app as a child process. It is a WindowServer client: every top-level X window, title bar included, becomes a WindowServer window, and X input comes from WindowServer. | WindowServer, X clients |
| **X clients** | xterm and anything else started from the menu or a shell, with `DISPLAY` and `XAUTHORITY` set. | `Xnextbsd` |

```
 WindowServer ── composites ──┬── XLibre.app windows (menus, panels)
                              └── Xnextbsd windows (one per top-level X window)
   XLibre.app ── XCB ── Xnextbsd ── X11 ── xterm, …
       └── window manager: reparents X windows, draws NextBSD title bars into the frame
```

## The X server: `Xnextbsd`

- **Model:** built on XLibre's `miext/rootless`, with XQuartz's `xpr` layer (about 1,700 lines: `hw/xquartz/xpr/xprFrame.c`, `xprScreen.c`, `xprCursor.c`, `xprEvent.c`) as the template.
- **Why rootless:** WindowServer's client API is close to a one-for-one match for Apple's Xplugin, which `rootless` was written to drive:
  - create window, set frame, order, set level;
  - a shared buffer to draw into;
  - damage and commit.

  Clients place windows at absolute positions, which Wayland doesn't allow. That's why Xwayland is a poor template here, and XLibre has removed it anyway.
- **`rootless` is maintained in XLibre:** it's already ported to XLibre's hook API, with fixes through 2026.
- **New code:** `hw/nextbsd`, about 2,500–3,500 lines of C.
  - **Screen:** connect with libWindowServerClient and take the size from the welcome. 24-bit TrueColor, `fbScreenInit` with no framebuffer of its own, `DamageSetup`, `RootlessInit`. WindowServer's connection runs in the server's main loop with `SetNotifyFd`, on one thread.
  - **Frames:** the 11 required `RootlessFrameProcsRec` procs.
    - Create, move, resize, restack and unmap a WindowServer window and its buffer.
    - Hand the buffer to `rootless` to draw into.
    - Damage, then commit.
    - Depth-24 windows are opaque.
  - **Override-redirect windows:** menus and tooltips get `WS_LEVEL_POPUP_MENU` with `NO_KEY | NO_ACTIVATE`.
  - **Keyboard:** WindowServer keycodes are XKB keycodes (evdev + 8), the same as X's evdev keycodes, so they pass straight through. The keymap comes from WindowServer (see the protocol section). Held keys and buttons are released when another app becomes active.
  - **Pointer:** absolute screen positions, buttons and scroll (v120) from WindowServer events.
  - **Cursor:** X cursors become custom WindowServer cursors.
  - **Focus:** WindowServer's key window and X input focus kept in step, through the window manager.
  - **Screen changes:** resize the root and reposition windows, with RandR later.
  - **Tearing:** WindowServer composites straight from a window's shared buffer, so `Xnextbsd` keeps two buffers per window and copies the damaged area across before each commit, as Xwayland's window buffers do.
- **Rendering:** software only at first (fb and pixman). GLX/glamor acceleration is later work.

## The app: XLibre.app (this repo)

- **Starts the server:** `Xnextbsd -displayfd N -nolisten tcp -auth ~/.Xauthority` as a child, with a fresh MIT-MAGIC-COOKIE. `-displayfd` picks a free display. Children get `DISPLAY` and `XAUTHORITY`.
- **Opens an xterm on launch** (the `XLibreAppToRun` default, `/usr/X11/bin/xterm`), unless XLibre.app was opened to run something else.
- **Window manager:** this repo's XCB window manager runs inside XLibre.app.
  - It reparents X windows and draws title bars with the NextBSD theme. `URSThemeIntegration.m` already draws GNUstep title bars through GSTheme into a bitmap that's put into the X frame, and nothing in that path needs the X11 GNUstep backend.
  - The X frame window is the WindowServer window, so the title bar moves, stacks and shows with it.
  - The first bring-up of `Xnextbsd` can use `twm` (already built by nextbsd-xlibre) before XLibre.app is ready.
- **Menus**, NeXTSTEP-style:
  - XLibre: About, Preferences;
  - Applications: xterm, plus a list set in the defaults; a Customize… panel comes later;
  - Windows: later;
  - Hide;
  - Quit.

  Quit asks "Quit XLibre? All X11 applications will close." unless no X program is running.
- **Hide:** orders all X windows out on WindowServer without unmapping them in X.
- **Dock:** one tile for XLibre, as XQuartz has. Double-clicking it brings back the last-used X window. XLibre.app must not set `GSSuppressAppIcon` for itself, unlike today's WindowManager.app.
- **Clipboard:** an xpbproxy-style bridge inside XLibre.app.
  - It owns the X selections on behalf of NSPasteboard (gpbs) and watches for new owners with XFixes.
  - First milestone: text both ways, CLIPBOARD ↔ General pasteboard, TARGETS, and INCR for large transfers.
  - Later: PRIMARY, images, drag and drop.
  - libs-back's `Tools/xpbs.m` is the design to copy. gpbs can't do this itself, because it opens `DISPLAY` once at login, before any X server exists.
- **Code from this repo:**
  - **Kept:** `xcb/` (connection, window, frame, title bar, ICCCM/EWMH, shape, cursor, selection), `URSThemeIntegration`, `URSDecorationMetrics`, `URSTitlebarController`, `URSFocusManager`, and a slimmed `URSHybridEventHandler`.
  - **Dropped:** the compositing manager (WindowServer composites), the Alt-Tab switcher and keyboard grabs (WindowServer will own Command-Tab), snapping, the Gershwin menu, and the logic that skips GNUstep clients (none are X clients on WindowServer).

## What WindowServer needs (apps-windowserver)

**Before the first milestone:**

1. **One app across two connections.** WindowServer treats each connection as an app. If XLibre.app and `Xnextbsd` connect separately, clicking an xterm makes `Xnextbsd` the active app: XLibre.app's menu disappears, and Command-key shortcuts go to the X server.
   - Fix: a hello option that joins another connection's app. XLibre.app hands `Xnextbsd` its client id and token, and WindowServer treats both connections as XLibre.
   - XQuartz avoids this by running the server inside X11.app, but that doesn't suit a GNUstep app driving a C X server.
2. **The keymap.** A `WS_EVENT_KEYMAP` carries the compiled XKB keymap (`xkb_keymap_get_as_string`), repeat delay and rate, at welcome and whenever the keymap changes.
3. **Modifier state.** A `WS_EVENT_MODIFIERS` carries depressed, latched and locked modifiers and the layout group, as XKB masks. Today's six coarse bits lose AltGr and layout groups. Also: the keys still held when an app becomes active.
4. **Opaque buffers.** A `WS_FORMAT_XRGB8888` window buffer, so depth-24 windows don't rely on the opaque flag.
5. **Restack notice.** WindowServer raises a window on click without telling its owner, so X's stacking order goes stale. A `WS_EVENT_WINDOW_ORDERED` notice fixes that.

**Later:**

- pointer grabs, for click-release-click menus;
- a cursor per window;
- frame and buffer in one commit, for flicker-free resizes;
- client-chosen window ids, or a non-blocking create;
- input regions for shaped windows;
- pointer warp and query, limited to the active app;
- actually sending `SCREEN_CHANGED`;
- hash lookups and a higher descriptor limit;
- per-X-app Dock and Command-Tab entries.

## Build and packaging

- **The source:** `Xnextbsd` must be compiled inside XLibre's source tree. The server's core libraries (dix, mi, fb, os) are never installed, so it can't be built out of tree. It's built **in this repo**:
  - fetch the same pinned XLibre tarball nextbsd-xlibre uses (`sources.lock` URL and SHA-256);
  - apply nextbsd-xlibre's patch series, plus one patch of this repo's own that adds `hw/nextbsd` and a `-Dxnextbsd` option;
  - build with `-Dxorg=false -Dxnextbsd=true` and the same font, XKB and log paths as Xorg.
- **Why not in nextbsd-xlibre:**
  - `rootless` sets `ROOTLESS` in `dix-config.h` globally, which changes shared code Xorg is built from, so it has to be a separate build anyway.
  - Building here leaves nextbsd-xlibre, its CI and the Xorg package untouched.
  - **Cost:** this repo has to follow nextbsd-xlibre's XLibre version.
- **Dependencies, already installed on a desktop system:** the X libraries and headers in `/usr/X11`, from nextbsd-xlibs and nextbsd-xlibre; libWindowServerClient and its headers in `/usr`, from apps-windowserver; Mach and launch libraries in `/usr/lib/system`. xterm and twm are already built by nextbsd-xlibre.
- **Install:** nothing is hard-coded to a system path, and nothing needs root.
  - `Xnextbsd` is installed inside the app bundle (`XLibre.app/Resources/Xnextbsd`), and XLibre.app runs it from there. It isn't set-uid, and WindowServer accepts any user's connection.
  - XLibre.app installs with `gmake install` into whichever GNUstep domain the user chooses, like the other apps (`~/Applications` with `GNUSTEP_INSTALLATION_DOMAIN=USER`).
  - [pkgdemon/nextbsd-gnustep-apps](https://github.com/pkgdemon/nextbsd-gnustep-apps)' `install-apps.sh` builds it with the other apps.
  - Base packaging comes later, when WindowServer joins the base chain.
- **CI:** static checks, in nextbsd-xlibre's style:
  - `Xnextbsd`'s library dependencies (WindowServer and Mach, no DRM, udev or libinput);
  - not set-uid;
  - compiled-in paths;
  - no build-host paths.

## Milestones

| # | Milestone | Done when | Estimate |
|---|---|---|---|
| M1 | **xterm works** | `Xnextbsd` runs on WindowServer with twm and xterm (from `/usr/X11/bin`). Windows appear with frames, typing and the mouse work, windows move by their title bars, popup menus show. WindowServer items 1–5 are in. | 3–4 weeks |
| M2 | **XLibre.app** | Launching XLibre.app starts the server, its own window manager with NextBSD title bars, and an xterm. App menu, Applications menu, Hide, Quit with confirmation, one Dock tile, text clipboard. WindowManager.app is retired. | 2–3 weeks |
| M3 | **Polish** | Double buffering and frame pacing, cursor per window, shaped windows, pointer grabs and warps, RandR, PRIMARY and image clipboard, Customize… panel, Windows menu. | 3–5 weeks |
| M4 | **Later** | GLX/glamor acceleration, per-X-app Dock tiles and Command-Tab entries, launchd socket-activated `DISPLAY` (after nextbsd-userland#372), base packaging. | — |

## Rules

- Pinned upstream source with SHA-256 and a `patches/` series ([Source repo conventions](https://github.com/nextbsd/nextbsd-userland/wiki/Source-Repo-Conventions)).
- No FreeBSD packages, ports or ports tools; no Wayland, D-Bus or Avahi.
- Nothing may degrade the existing Xorg; nextbsd-xlibre is not changed.
- No VT switching.
- CI as-is is the only gate.
- Agents open PRs and never merge.

## Decisions (2026-11-11)

1. **Activation:** WindowServer gets the "join app" option, so XLibre.app and `Xnextbsd` are one app. The server is not embedded in XLibre.app.
2. **WM ↔ server channel:** minimal, covering focus, hide and window levels. It grows when needed.
3. **`DISPLAY` for Terminal and other non-X shells:** not set. X programs start from XLibre's xterm or its Applications menu until launchd per-user sessions work (nextbsd-userland#372).
4. **Dock:** one XLibre tile, as XQuartz has.
5. **Install:** no hard-coded system path. XLibre.app installs as the user, wherever they choose, with `Xnextbsd` inside the bundle.
6. **Rendering:** software only to start; acceleration in M4.
