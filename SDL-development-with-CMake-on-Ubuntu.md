## Install SDL

```bash
sudo apt install libsdl2-dev
sudo apt install libjpeg-dev libwebp-dev libtiff5-dev libsdl2-image-dev
```

The `SDL_image` doesn't have any CMake file.
Let's fix that:

We need to create `/usr/lib/x86_64-linux-gnu/cmake/sdl2_image/sdl2_image-config.cmake` file with this content:

```CMake
set(prefix "/usr")
set(exec_prefix "${prefix}")
set(libdir "${prefix}/lib/x86_64-linux-gnu")
set(SDL2_IMAGE_PREFIX "/usr")
set(SDL2_IMAGE_EXEC_PREFIX "/usr")
set(SDL2_IMAGE_INCLUDE_DIRS "${prefix}/include/SDL2_image")
set(SDL2_IMAGE_LIBRARIES "-lSDL2_image")
```

Step by step instructions:

```bash
cd /usr/lib/x86_64-linux-gnu/cmake/
sudo mkdir sdl2_image
cd sdl2_image
sudo vi sdl2_image-config.cmake
```

If you are new to `vi`, here is the path:
* type `i` to enter the "insert mode",
* then copy the file content from above and paste it to the terminal,
* then press `esc : w q enter` - to write the file and quit.

## Use in project

Add to your `CMakeLists.txt`:

```Cmake
find_package(SDL2 REQUIRED)
find_package(SDL2_image REQUIRED)

#add do include_directories:
include_directories(.... ${SDL2_INCLUDE_DIRS} ${SDL2_IMAGE_INCLUDE_DIRS})

# add do target
target_link_libraries(...TARGETNAME...
    ....
    ${SDL2_LIBRARIES}
    ${SDL2_IMAGE_LIBRARIES})

```
