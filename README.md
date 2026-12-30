# Stecyk3D

> **Experimental.** First release. It draws most scenes the way the Bryce programs do and refuses, with a reason, what it cannot draw. Read [the known differences](docs/manual/troubleshooting.md) before relying on a picture.

Stecyk3D is a renderer, written in Rust with no third-party dependencies, that draws Bryce 3.0, 3.1 and 5.0 scenes the way those programs do, and a Blender add-on ("Stecyk3D for Blender") that lets you render your Blender scenes with it: F12, the Rendered viewport, Bryce material, sky and light nodes in the Shader Editor, Bryce shapes and terrains in the Add menu, and import of saved `.br3` / `.br5` scenes. The renderer is a separate program the add-on starts, so it also runs on its own from the command line.

![Stecyk3D in Blender: the Rendered viewport, a Bryce material's nodes in the Shader Editor and the Bryce material panel](docs/images/blender-window.png)

| | |
|---|---|
| ![Chrome, glass and gold spheres on a mirrored checkerboard](docs/images/chrome-glass.png) | ![A terrain over water under a hazy sky](docs/images/landscape.png) |
| ![A Tree Lab tree against a sunset](docs/images/sunset-tree.png) | ![Marble textures on a sphere, cone and torus](docs/images/procedural.png) |

*Scenes made in Blender with the add-on and rendered with F12: rendered as Bryce 5.0, except the marbles (Bryce 3.1).*

## Install

There is no ready-made download. You build Stecyk3D from this repository; it takes a few commands.

**You need:**

- [Rust](https://rustup.rs) 1.85 or newer
- Blender 4.2 or newer (tested with 5.2)
- Your own install of Bryce 3D 3.0, Bryce 3D 3.1 or Bryce 5.0. Any one of them is enough.

**1. Get the source.** Clone this repository, or press *Code > Download ZIP* on GitHub and unpack it. That ZIP is the source code, not the add-on: Blender cannot install it. Open a terminal in the folder that holds `Cargo.toml`.

**2. Build the renderer.** This puts the programs in `~/.cargo/bin`, where the add-on finds them:

```
cargo install --path . --locked
```

**3. Build the add-on.** This makes `stecyk3d-0.1.0.zip` in the same folder:

```
blender --command extension build --source-dir blender_addon/stecyk3d --output-dir .
```

If your terminal does not know `blender`, use the full path to it. In Windows PowerShell, for example:

```
& "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" --command extension build --source-dir blender_addon/stecyk3d --output-dir .
```

**4. Install the add-on in Blender.** Go to *Edit > Preferences > Get Extensions*, open the small arrow menu at the top right, choose *Install from Disk...* and pick `stecyk3d-0.1.0.zip`.

**5. Connect your Bryce.** In *Edit > Preferences > Add-ons > Stecyk3D*, fill in the folder of each Bryce version you own and press **Make substrate**. You do this once.

**6. Render.** In the Render properties, set *Render Engine* to **Stecyk3D** and press F12.

The [installing guide](docs/manual/installing.md) has more detail, and [troubleshooting](docs/manual/troubleshooting.md) helps when something is not found.

### Why you need your own Bryce

The renderer needs some fixed data tables and a few data files (a moon picture, a star catalogue, tree leaves, preset libraries). **None of it is in this package.** *Make substrate* (the program `stecyk3d-extract`) reads them on your machine from your own Bryce and writes a private "substrate" file. Without it, a render stops and says what is missing.

### Programs and where the add-on looks for them

The add-on does not contain the programs. `cargo build --release` works too, if you would rather not install them; they land in `target/release/`. For each program (`stecyk3d-render`, `stecyk3d-extract`) it looks, in order: the path set under Advanced in the add-on preferences; a `bin` folder beside the add-on; a folder on `PATH`; `$CARGO_TARGET_DIR/release`, a `target/release` in a folder above the add-on, and `~/.cargo/bin`.

## Documentation

- [User manual](docs/manual/README.md): installing, the substrate, rendering from Blender, command line, known limits.
- [How it works](docs/how-it-works/README.md): architecture, renderer, add-on, testing, extending.
- [CHANGELOG.md](CHANGELOG.md)

## Licence

- The Rust renderer and tools (everything outside `blender_addon/`): **MIT**, see [LICENSE](LICENSE).
- The Blender add-on (`blender_addon/`): **GPL-3.0-or-later**, see [blender_addon/stecyk3d/LICENSE](blender_addon/stecyk3d/LICENSE). Blender requires this for add-ons that use its Python API.
- Third-party code and notices: [THIRD-PARTY.md](THIRD-PARTY.md).

"Bryce" is a trademark of its owners; Stecyk3D is an independent project, not affiliated with or endorsed by them.
