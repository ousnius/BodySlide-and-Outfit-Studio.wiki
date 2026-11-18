# Installing BodySlide and Outfit Studio on Linux

This page is for end users installing an existing Linux build of BodySlide and Outfit Studio. If you want to build from source, see [Building BodySlide and Outfit Studio on Linux](https://github.com/ousnius/BodySlide-and-Outfit-Studio/wiki/Building-on-Linux).

## Install runtime dependencies

BodySlide and Outfit Studio need wxWidgets 3.2 or newer, the wxWidgets OpenGL runtime, and GLEW. Builds made with the default options (like the CI builds) also need the Bullet physics libraries and the OpenEXR library.

On Ubuntu 24.04, the wxWidgets and GLEW runtime packages are:

```sh
sudo apt install libwxgtk3.2-1t64
sudo apt install libwxgtk-gl3.2-1t64
sudo apt install libglew2.2
```

Older Ubuntu releases may name the GLEW runtime differently, e.g. `libglew2.1`. The Bullet and OpenEXR runtime package names carry their library version and differ between releases. Installing `libbullet-dev` and `libopenexr-dev` pulls in the matching runtime packages.

Package names vary by distribution. If your package manager uses different names, look for the wxWidgets 3.2 GTK runtime, wxWidgets GL runtime, GLEW, Bullet and OpenEXR runtime packages.

To see which libraries are still missing, run this in the BodySlide directory:

```sh
ldd ./OutfitStudio | grep "not found"
```

## Install the build

A Linux build should include these program files:

- `BodySlide`
- `OutfitStudio`
- `res/`
- `lang/` (translations)
- the default settings and template files `BodySlide.xml`, `BuildSelection.xml`, `Config.xml`, `OutfitStudio.xml` and `RefTemplates.xml`

Copy all of them into the BodySlide directory in your game or modding setup. Keep `res` in the same directory as the executables. If the BodySlide directory already has its own XML files from an earlier install, keep those, as they hold your settings.

The `res` directory contains required program data such as XRC files, icons, shaders, and images. BodySlide and Outfit Studio search for `res` next to the executables by default, so the programs will not start correctly if only the executables are copied.

## Mark the executables as runnable

If the files are not already marked executable, run this from the BodySlide directory:

```sh
chmod +x BodySlide OutfitStudio
```

## Start the programs

From the BodySlide directory:

```sh
./BodySlide
./OutfitStudio
```

If either program fails to start because a shared library is missing, install the matching runtime package for your distribution and try again.