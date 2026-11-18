# Build and run

## Requirements

- A C compiler: MinGW-w64, MSVC, or GCC
- CMake 3.14 or newer
- raylib. CMake uses a local install when it finds one and downloads a compatible release otherwise.

Any editor works. Code::Blocks is only used for the final submission, because the course asks for a Code::Blocks project file.

## Build from source

1. Clone the repository.
2. Configure: `cmake -S . -B build`
3. Build: `cmake --build build`
4. Run the executable in `build/`. On Windows it is `CMSC11-Machine-Problem.exe`.

The build must finish with zero errors and zero warnings. A warning means the build is not ready to push.

On launch, a console window asks for New Game, Continue, or Quit. The game window opens after that.

## Install from the installer

Run `LeeGoSetup.exe`. It installs the game with raylib, assets, and music, and adds a desktop shortcut. No other install is needed.

The installer must be tested on a clean computer before the Final Build review. Record the result in a comment on the installer story.

## Files the game writes

| File | Contents |
| --- | --- |
| `lee_save.txt` | Current level, hearts, lives, bubbles popped, item flags, elapsed time |
| `lee_scores.txt` | Time and bubble total for each completed run |

Both files sit next to the executable. Deleting them resets progress.

## Files the game reads

| File | Contents |
| --- | --- |
| `level1.txt` | Text tile map for the library |
| `level2.txt` | Text tile map for the dormitory corridors |
| `level3.txt` | Text tile map for the bathrooms, including the Goalie arena |

## If the build fails

Check these in order:

1. CMake found a compiler. `cmake -S . -B build` prints the toolchain it selected.
2. raylib resolved. If the download step fails, install raylib locally and configure again.
3. The build log shows no missing `.c` file. A new module needs a source, a header, and an entry in `CMakeLists.txt`.

Do not commit a fix for a build break on `main` without telling the team in the group chat.
