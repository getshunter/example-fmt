# `{fmt}` CI converted to Shunter

This repository is a showcase fork of [`fmtlib/fmt`](https://github.com/fmtlib/fmt) demonstrating how a real cross-platform C++/CMake build runs identically **locally** (with breakpoints and variable inspection in [Shunter](https://getshunter.github.io/)) and **in GitHub Actions** using [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** Separate [`linux.yml`](.github/workflows-upstream/linux.yml) and [`windows.yml`](.github/workflows-upstream/windows.yml) workflows mixing bash, PowerShell, and OS-specific CMake/CTest steps (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One cross-platform Flowbook: [`fmt.flowbook`](fmt.flowbook)
    - **`main`** (CI entry point): Strictly uses `Ninja` (`configure` → `build` → `test` → `install` + `find_package` consumer check, with optional ASan/UBSan and CTest JUnit XML reporting).
    - **`local-windows-ninja`** (*Local Development*): Locates Visual Studio via `vswhere.exe`, initializes `VsDevCmd.bat` (x64), and runs the full Ninja build, CTest suite, and `find_package` consumer check right from Shunter desktop without needing a Developer Command Prompt.
    - **`dev-build`** (*Local Development*): Runs the exact same pipeline using CMake's auto-detected default generator (Visual Studio on Windows or Makefiles on Linux) into separate `build-local/` / `install-local/` folders.
    - **`check-dev-env`** & **`install-dev-tools`** (*Local Development*): Inspect local build tools (including Visual Studio's bundled CMake/Ninja) or install Ninja via `winget` / `apt-get`.
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) running 4 matrix variants across `ubuntu-24.04` and `windows-2022`.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64).
2. Clone this repository and open `fmt.flowbook` in Shunter.
3. Run **`Check local dev environment`** (`check-dev-env`) if you're unsure what's on `PATH`, or run **`Local build (default CMake generator)`** (`dev-build`) to build with Visual Studio / Makefiles immediately.
4. Press **`F10`** to start debugging from the top of the active Flow, step through `configure`, `build`, `test`, and `install`, inspect variables (`BuildType`, `CxxStandard`, `BuildShared`, `Sanitizers`), and view the generated HTML build report and **Test Results** tab.

*(If CMake is installed outside `PATH`, set `tools.cmake` and `tools.ctest` in Shunter's **Machine Settings** tab.)*

Or run headlessly with `shunt`:

```sh
shunt run fmt.flowbook --flow dev-build --html-log .shunter/report.html
```
