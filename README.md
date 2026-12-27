# teamspeak3-wayland

An Arch Linux package that runs TeamSpeak 3.6.2 with native Wayland windows. It pairs the client from Arch’s `teamspeak3` package with system Qt 5 and a patched EGL plugin loaded only by TeamSpeak.

## Install and run

Quit TeamSpeak, then run these commands as a regular user with `git` and `base-devel` installed:

```sh
git clone https://github.com/ColdLemonTea/teamspeak3-wayland.git
cd teamspeak3-wayland
makepkg -si
```

If `teamspeak3` is installed, accept pacman’s prompt to remove it. The new package uses the same desktop entry, `ts3server://` links and settings in `~/.ts3client/`.

Open **TeamSpeak 3** from your launcher or run `teamspeak3` in a Wayland session. Keep XWayland enabled: the client still calls `XQueryKeymap()` for keyboard input.

## How it works

Arch’s [workaround for FS#57366](https://bugs.archlinux.org/task/57366) starts the client with `-platform xcb`. Switching to system Qt 5 and `-platform wayland` gets the Wayland plugin loaded, but exposes a crash during TeamSpeak’s startup OpenGL probe.

In GDB, `QOpenGLContext::create()` succeeded, but `makeCurrent()` returned `false` for a temporary `QWindow` with no EGL surface. TeamSpeak then called `glGetString()` through an uninitialized `QOpenGLFunctions` object and hit an assertion.

QtWayland added a guard for [QTBUG-88277](https://bugreports.qt.io/browse/QTBUG-88277) to prevent a second hide event from binding a context after a Qt Quick window had lost its surface. The same guard blocks TeamSpeak’s startup probe on drivers that support `EGL_KHR_surfaceless_context`.

The [patch](qtwayland-surfaceless-context.patch) changes the guard in `QWaylandGLContext::makeCurrent()`:

```diff
-    if (eglSurface == EGL_NO_SURFACE && m_supportSurfaceLessContext) {
+    if (eglSurface == EGL_NO_SURFACE && !m_supportSurfaceLessContext) {
         return false;
     }
```

With the extension available, Qt now calls `eglMakeCurrent()` without a surface, so TeamSpeak can query the GPU before its window appears.

The [PKGBUILD](PKGBUILD) builds just the EGL integration plugin under the key `teamspeak3-egl`. The [launcher](teamspeak3) selects it through `QT_WAYLAND_CLIENT_BUFFER_INTEGRATION` and disables Chromium GPU acceleration in Qt WebEngine to avoid `EGL_BAD_CONTEXT` when creating a shared context.
