# Building BodySlide and Outfit Studio on Linux

This page is for developers building BodySlide and Outfit Studio from source on Linux. If you already have a Linux build and only want to install it, see [Installation on Linux](https://github.com/ousnius/BodySlide-and-Outfit-Studio/wiki/Installation-on-Linux).

## Getting the source

The repository uses a git submodule for the [nifly](https://github.com/ousnius/nifly) NIF library and Git LFS for binary files: the reference skeletons in `res` (`*.nif`, `*.hkx`) and most of the test data in `tests/data`. Install Git LFS (`sudo apt install git-lfs` on Ubuntu) before cloning, then clone with submodules:

```sh
git lfs install
git clone --recursive https://github.com/ousnius/BodySlide-and-Outfit-Studio.git
```

For an existing clone, run `git submodule update --init --recursive` and `git lfs pull`. Without LFS, the skeleton files in `res` are small text pointers and Outfit Studio can't load its reference skeletons.

## Build requirements

- CMake 3.16 or newer (3.20 for `ctest --test-dir` as used below; with an older version, run `ctest` from inside the build folder).
- A C++17 compiler and normal build tools.
- wxWidgets 3.2 or newer, including the OpenGL component.
- OpenGL, GLU, and GLEW development files.
- DirectX-Headers development files.
- Optional: Autodesk FBX SDK for Outfit Studio FBX import/export support.
- Optional: Bullet for the physics preview in BodySlide and Outfit Studio.
- Optional: OpenEXR 3 for HDRi backgrounds.
- Optional: Catch2 3.x if you want to build the `BSOSTests` target.

If you want a CI-like Linux dependency set on Ubuntu, install:

```sh
sudo apt install build-essential cmake directx-headers-dev gcc g++ libbullet-dev libglew-dev libgl1-mesa-dev libglu1-mesa-dev libopenexr-dev libwxgtk3.2-dev ninja-build pkg-config
```

If you want to build the tests as well, add Catch2:

```sh
sudo apt install catch2
```

Package names vary by distribution. The important parts are wxWidgets 3.2 or newer, wxWidgets OpenGL support, GLEW, and the DirectX-Headers package used by the current Linux build.

## wxWidgets notes

If you get errors about an ABI mismatch, wxWidgets was built with a different compiler version than BodySlide and Outfit Studio. Build both with the same compiler.

Either GTK 2 or GTK 3 can work. GTK 2 tends to have more background color problems. GTK 3 can distort some widgets because they do not have enough space.

Some wxWidgets configure options, such as `--enable-universal`, can produce a broken wxWidgets library for this project. Prefer as few wxWidgets build options as possible. Some distribution-provided wxWidgets packages are also broken, so you may need to build wxWidgets yourself.

## Building wxWidgets with CMake

If you build wxWidgets with CMake, install it to a local prefix:

```sh
cmake -S /path/to/wxWidgets -B wx-build -DCMAKE_BUILD_TYPE=Release -DwxBUILD_TOOLKIT=gtk3 -DCMAKE_INSTALL_PREFIX=$HOME/opt/wxwidgets-gtk3
cmake --build wx-build --parallel
cmake --install wx-build
```

Then configure BodySlide and Outfit Studio with that prefix:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=$HOME/opt/wxwidgets-gtk3
```

The project first looks for an installed wxWidgets CMake package and then falls back to CMake's `FindwxWidgets` module, which uses `wx-config` on Linux.

If CMake still does not find wxWidgets, point it directly at the package directory or root:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DwxWidgets_DIR=$HOME/opt/wxwidgets-gtk3/lib/cmake/wxWidgets
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DwxWidgets_ROOT=$HOME/opt/wxwidgets-gtk3
```

## Building wxWidgets with configure and make

For a wxWidgets build made with `configure` and `make` instead of CMake, pass the `wx-config` path:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DwxWidgets_CONFIG_EXECUTABLE=$HOME/opt/wxwidgets-gtk3/bin/wx-config
```

## Configure and build BodySlide and Outfit Studio

From the repository root:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release
cmake --build Release --parallel
```

To match the Linux CI configuration more closely:

```sh
cmake -S . -B build/ubuntu-gcc-relwithdebinfo \
	-G Ninja \
	-DCMAKE_BUILD_TYPE=RelWithDebInfo \
	-DBSOS_ENABLE_FBXSDK=OFF

cmake --build build/ubuntu-gcc-relwithdebinfo --parallel
```

The possible values for `CMAKE_BUILD_TYPE` are:

- `Release`
- `RelWithDebInfo`
- `Debug`
- `MinSizeRel`
- Empty, for no explicit build type

Useful build options:

```sh
cmake --build Release --verbose
cmake --build Release --parallel 4
```

## Building and running tests

The optional Catch2-based test target is disabled by default.

Enable it during configure:

```sh
cmake -S . -B build/ubuntu-gcc-relwithdebinfo \
	-G Ninja \
	-DCMAKE_BUILD_TYPE=RelWithDebInfo \
	-DBSOS_BUILD_TESTS=ON \
	-DBSOS_ENABLE_FBXSDK=OFF
```

Then build and run the tests:

```sh
cmake --build build/ubuntu-gcc-relwithdebinfo --target BSOSTests --parallel
ctest --test-dir build/ubuntu-gcc-relwithdebinfo --output-on-failure
```

For more details, see [Running Tests](https://github.com/ousnius/BodySlide-and-Outfit-Studio/wiki/Running-Tests).

## Selecting a compiler

Set `CC` and `CXX` before running CMake:

```sh
CC=clang CXX=clang++ cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release
```

The build directory must be empty when you change compilers. Otherwise, CMake keeps using the compiler it found during the first configure. Build wxWidgets with the same compiler; the wxWidgets configure script also uses `CC` and `CXX`.

## FBX SDK support

FBX SDK support is optional. By default, CMake enables FBX support when it can find the SDK and builds Outfit Studio without FBX import/export when it cannot.

To disable FBX support explicitly:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DBSOS_ENABLE_FBXSDK=OFF
```

An SDK in a `fbxsdk` folder next to the repository is found without any options. To enable FBX support from another location, pass the SDK root with `BSOS_FBXSDK_ROOT`, the legacy `fbxsdk_dir` cache variable, or the `FBXSDK_ROOT` or `FBX_SDK_ROOT` environment variable:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DBSOS_FBXSDK_ROOT=/opt/fbxsdk
```

## Bullet physics support

Bullet powers the physics preview in BodySlide and Outfit Studio, which simulates HDT-SMP physics XMLs referenced by the loaded meshes. It is optional: without Bullet both applications build normally, and their physics controls (the Physics pane on Outfit Studio's Bones tab, the physics controls of BodySlide's preview) stay hidden.

The simulation itself is a port of the physics core of [Faster HDT-SMP](https://github.com/DaymareOn/hdtSMP64) (GPL-3.0, the same license as this project), so the preview behaves like the game plugin. See `src/physics/hdt/README.md` in the repository for the port notes.

`BSOS_ENABLE_BULLET` defaults to `ON`, and CMake enables the feature when it finds Bullet. The configure output tells you which happened:

```text
-- Bullet found: /usr/include/bullet
-- Bullet not found; building without physics preview support
```

On Ubuntu, `libbullet-dev` from the dependency list above is all you need. Other distributions ship the same library under names such as `bullet-devel` or `bullet`.

To disable the physics preview explicitly:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DBSOS_ENABLE_BULLET=OFF
```

CMake first looks for a Bullet config package (`BulletConfig.cmake`) and falls back to CMake's bundled `FindBullet` module, which is what distribution packages are normally found by. For a Bullet you built and installed yourself, add its prefix:

```sh
cmake -S . -B Release -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=$HOME/opt/bullet3
```

## OpenEXR (HDRi environments)

OpenEXR lets Outfit Studio load the `.exr` HDRi images in `res/hdri` as backgrounds that also light Complex Material, True PBR and Starfield material shading. It is optional: without it both applications build normally, but Outfit Studio has no HDRi backgrounds.

`BSOS_ENABLE_OPENEXR` defaults to `ON`, and CMake enables the feature when it finds OpenEXR 3. The configure output tells you which happened:

```text
-- OpenEXR found: HDRi environments enabled
-- OpenEXR not found; building without HDRi environment support
```

On Ubuntu, `libopenexr-dev` from the dependency list above is all you need. A source build of OpenEXR and Imath installed next to the repository as `openexr/install` and `Imath/install` is found without any options; any other install can be passed with `CMAKE_PREFIX_PATH`. To disable it explicitly, pass `-DBSOS_ENABLE_OPENEXR=OFF`.

Only the C library `OpenEXRCore` is linked, not the C++ `OpenEXR` (Imf) library, because the FBX SDK carries its own copy of Iex that clashes with it.

## Runtime files for local testing

The `BodySlide` and `OutfitStudio` executables must be able to find the `res` directory. It contains required program data such as XRC files, icons, shaders, and images.

By default, the executables look for `res` in the same directory as the executables. When copying a local build into the BodySlide directory inside a game or modding setup, copy the whole `res` directory with the executables.

The Linux CI package also includes `lang/` (translations) and the default XML files from the repository root: `BodySlide.xml`, `BuildSelection.xml`, `Config.xml`, `OutfitStudio.xml` and `RefTemplates.xml`.