# `{fmt}` CI converted to Shunter

This repository is a showcase fork of [`fmtlib/fmt`](https://github.com/fmtlib/fmt) demonstrating how a real cross-platform C++/CMake build runs identically **locally** (with breakpoints and variable inspection in [Shunter](https://getshunter.github.io/)) and **in GitHub Actions** using [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** Separate [`linux.yml`](.github/workflows-upstream/linux.yml) and [`windows.yml`](.github/workflows-upstream/windows.yml) workflows mixing bash, PowerShell, and OS-specific CMake/CTest steps (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One cross-platform Flowbook: [`fmt.flowbook`](fmt.flowbook) (`configure` → `build` → `test` → `install` + `find_package` consumer check, with optional ASan/UBSan and CTest JUnit XML reporting).
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) running 4 matrix variants across `ubuntu-24.04` and `windows-2022`.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64).
2. Clone this repository and open `fmt.flowbook` in Shunter.
3. Press **`F10`** to start debugging from the top of the `main` Flow, step through `configure`, `build`, `test`, and `install`, inspect variables (`BuildType`, `CxxStandard`, `BuildShared`, `Sanitizers`), and view the generated HTML build report and **Test Results** tab.

Or run headlessly with `shunt`:

```sh
shunt run fmt.flowbook --var BuildType=Release --var CxxStandard=20 --html-log .shunter/report.html
```
