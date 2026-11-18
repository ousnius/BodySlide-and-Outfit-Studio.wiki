# Running Tests

This page describes the current automated test setup for BodySlide and Outfit Studio.

## Overview

The top-level CMake build exposes an optional Catch2-based test target named `BSOSTests`.

Tests are disabled by default. Enable them by configuring CMake with:

```text
-DBSOS_BUILD_TESTS=ON
```

The test sources are in the `tests` folder, one file per area. They cover, among others:

- slider sets, base projects and add-on sliders, toggles and `BuildSelection.xml`
- Outfit Studio project operations, mesh analysis, deformation, refinement, mask transfer and surface fitting
- poses and pose fitting, animations and HKX files, cloth data
- physics XML files and physics chains
- BSA/BA2 archives, BGSM/BGEM material files and texture conversion
- Starfield materials, the material database, morph files and game data
- automation scripts in JSON and the MCP server protocol

## Requirements

- CMake 3.16 or newer (3.20 for `ctest --test-dir` as used below; with an older version, run `ctest` from inside the build folder)
- Catch2 3.x available to CMake
- A build tree configured with `BSOS_BUILD_TESTS=ON`
- The test data in `tests/data`, which is stored in Git LFS (run `git lfs pull` after cloning)

The tests link wxWidgets as well, so Catch2 has to use the same MSVC runtime as wxWidgets on Windows (static with the CI setup).

If you already configured the project without tests, rerun CMake with `BSOS_BUILD_TESTS=ON` before trying to build or run `BSOSTests`.

## Windows example

Using the same `vcpkg`-based dependency flow as the Windows CI build:

```powershell
.\vcpkg\vcpkg.exe install wxwidgets[debug-support]:x64-windows-static catch2:x64-windows-static bullet3:x64-windows-static openexr:x64-windows-static

$toolchain = "C:\path\to\vcpkg\scripts\buildsystems\vcpkg.cmake"

cmake -S . -B build\windows-x64-relwithdebinfo `
  -G "Visual Studio 18 2026" `
  -A x64 `
  -DCMAKE_TOOLCHAIN_FILE="$toolchain" `
  -DVCPKG_TARGET_TRIPLET=x64-windows-static `
  -DBSOS_BUILD_TESTS=ON `
  -DBSOS_ENABLE_FBXSDK=OFF

cmake --build build\windows-x64-relwithdebinfo --config RelWithDebInfo --target BSOSTests --parallel
ctest --test-dir build\windows-x64-relwithdebinfo -C RelWithDebInfo --output-on-failure
```

## Linux example

On Ubuntu, install the same core test dependency used in CI:

```sh
sudo apt install catch2
```

Then configure and run tests:

```sh
cmake -S . -B build/ubuntu-gcc-relwithdebinfo \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DBSOS_BUILD_TESTS=ON \
  -DBSOS_ENABLE_FBXSDK=OFF

cmake --build build/ubuntu-gcc-relwithdebinfo --target BSOSTests --parallel
ctest --test-dir build/ubuntu-gcc-relwithdebinfo --output-on-failure
```

## What CMake enables

When `BSOS_BUILD_TESTS=ON` is enabled, the build does the following:

- finds Catch2 3.x
- enables CTest
- builds the `BSOSTests` executable
- registers discovered Catch2 tests with `catch_discover_tests(...)`, run from the repository root
- passes the `tests/data` folder to the tests as `BSOS_TEST_DATA_DIR`
- registers exit code 4 as "skipped", so tests that skip themselves show as skipped in CTest instead of failed

The Visual Studio solution `BS_OS.sln` has a `BSOSTests` project as well (see [[Building on Windows (Visual Studio or CMake)]]).

You can also run the test executable directly, e.g. `build\windows-x64-relwithdebinfo\RelWithDebInfo\BSOSTests.exe`, and pass Catch2 options such as a test name or a `[tag]` to run only some tests.

## Optional real-data fixtures

Some tests check against real game files, which can't be part of the repository. Each is controlled by an environment variable. When it isn't set, the test is skipped automatically. This is normal and does not mean the rest of the test suite failed.

| Variable | Test |
|----------|------|
| `SF_MATERIAL_CDB_FIXTURE` | Path to a Starfield material database (`materialsbeta.cdb`, extracted from the game's archives). Checks parsing the real database. |
| `SF_MATERIAL_CDB_DUMP`, `SF_MATERIAL_CDB_DUMP_DIR` | Together with `SF_MATERIAL_CDB_FIXTURE`: material paths separated by `;`, and a folder to write their composed JSON to. A tool for looking into materials rather than a check. |
| `BSOS_SF_DATA_DIR` | Starfield's `Data` folder. Loads the vanilla body and its layered material from the game archives. |
| `BSOS_ARCHIVE_TEST_DIRS` | Folders with game archives, separated by `;` (e.g. a game's `Data` folder). Extracts every file of every archive. |
| `BSOS_MATERIALS_DIR` | A folder of extracted BGSM/BGEM material files (e.g. all of `Fallout4 - Materials.ba2`). Checks that each is written back byte for byte. |

The cloth data tests tagged `[.cloth-data-setup]`, `[.cloth-data-verify]`, `[.cloth-copy-setup]` and `[.cloth-copy-verify]` are hidden and only run when you ask for their tag. They create files for a manual check in Outfit Studio and verify its exports, using the folders in `BSOS_CLOTH_DATA_DIR` and `BSOS_CLOTH_COPY_DIR`.

Example on Windows PowerShell:

```powershell
$env:SF_MATERIAL_CDB_FIXTURE = "D:\path\to\materials.cdb"
ctest --test-dir build\windows-x64-relwithdebinfo -C RelWithDebInfo --output-on-failure
```

Example on Linux:

```sh
export SF_MATERIAL_CDB_FIXTURE=/path/to/materials.cdb
ctest --test-dir build/ubuntu-gcc-relwithdebinfo --output-on-failure
```

## Troubleshooting

### CMake says Catch2 was not found

Install Catch2 for the same toolchain and architecture as the rest of the build, then rerun CMake.

### No tests are discovered

Make sure the build directory was configured with `BSOS_BUILD_TESTS=ON`. If not, rerun CMake and rebuild `BSOSTests`.

### Some tests show as skipped

These are the fixture-backed tests above, whose environment variables are unset. They are optional.

### Tests fail to read NIF, HKX or archive test files

The files in `tests/data` are Git LFS pointers until you run `git lfs pull`.