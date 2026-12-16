---
title: Windows
description: Set up MSVC and the Windows SDK to build and run a GPUI app on Windows.
---

# Windows

Install the MSVC C++ build tools and Windows SDK to build your GPUI app.

## Supported versions {#supported-versions}

Test your app on the oldest Windows version you plan to support. The Windows
SDK version you build with is not a minimum runtime version.

## System dependencies {#system-dependencies}

1. Use the [Visual Studio Installer](https://visualstudio.microsoft.com/downloads/)
   to install **Desktop development with C++** in Visual Studio or
   [Build Tools for Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
   Select the MSVC C++ tools for your target architecture and a Windows 10 or
   Windows 11 SDK.

   If you downloaded `vs_BuildTools.exe`, select the workload by running this
   command from your download folder in PowerShell:

   ```powershell
   .\vs_BuildTools.exe --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended
   ```

2. Open the matching **Developer PowerShell** or **Native Tools Command Prompt**
   from the Start menu so the MSVC tools are available.
3. [Install or update stable Rust](../installation.md#requirements), then check
   the active toolchain and linker in your developer shell:

   ```sh
   rustc -vV
   where.exe link.exe
   ```

   The `host` line should show `x86_64-pc-windows-msvc` or
   `aarch64-pc-windows-msvc` for a native build. Check that the first `link.exe`
   result is under your Visual Studio or Build Tools installation, not a Git or
   MSYS folder. These steps don't cover the GNU toolchain.

## `gpui_platform` features {#gpui-platform-features}

Use `gpui_platform` without extra features for Win32 windows, Direct3D 11
graphics, and DirectWrite text. `font-kit` has no effect on Windows.

## Platform notes {#platform-notes}

Use a GPU and driver that support Direct3D 11. For a native `--release` build,
GPUI uses the Windows SDK's `fxc.exe` to compile and embed shaders. A default
debug build does not use `fxc.exe` at build time.

## Content-fit windows {#content-fit-windows}

A window can let its content choose its height during the same draw that lays
it out. Call `Window::register_content_fit` from the window-creation callback,
before the first frame. `registration` takes two closures:

- A **placement policy** receives the measured content size, the current
  window bounds, the current display's visible work area, and the scale factor.
  It returns the desired window bounds. Its width must equal the measured
  width. Returning the current bounds declines the fit, which leaves the
  existing viewport in place. GPUI does not move, clamp, or shrink the result
  into the work area; those decisions belong to the policy.
- An **after-commit hook** receives the accepted bounds and client-area size
  after the platform accepts the fit and before final layout and paint. Use it
  for window chrome that is not part of the element tree, such as a backdrop.

GPUI measures the root with the current content width and an unconstrained
height. Only the height is an output; width stays an input. After committing,
GPUI uses the accepted client size for final layout, so the frame is laid out
and painted at the final size rather than resizing in a later frame. This is
an opt-in window mode; windows that do not register keep filling their
viewport.

The Windows backend applies a commit on the window thread with a borderless,
focus-preserving `SetWindowPos`, then reads the accepted client size back in
logical pixels. `WM_SIZE` from that call updates the backend's logical size
and renderer without queueing an application resize callback, and the normal
deferred notification for the same rectangle is consumed without another fit.
This is the only place a platform window may apply bounds synchronously during
a draw. Do not call application observers from an OS callback or replace the
ordinary asynchronous resize path.

Other backends report content fit as unsupported: `register_content_fit`
returns `ContentFitError::Unsupported`, and the caller should leave the window
in its normal viewport-fill mode.

## Troubleshooting {#troubleshooting}

- If Cargo can't find `link.exe`, check that you've installed the C++ workload
  and reopen your developer shell.
- If a release build can't run `fxc.exe`, check that your Windows SDK includes
  it. GPUI can find it in an installed SDK even if it isn't on `PATH`. If GPUI
  still can't find it, set `GPUI_FXC_PATH` to the full path to `fxc.exe`.

For general build errors, see [Troubleshooting](../troubleshooting.md).
