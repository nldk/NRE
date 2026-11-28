# NRE (VulkanRenderer)

A Vulkan renderer built as a shared library (`librenderer.so`), with a C API (`libnre_c`, `include/nre.h`) and
[bindings for other languages](bindings/README.md).

## Dependencies

### Toolchain

| What | Version | Why |
|---|---|---|
| C++ compiler | GCC 15+ | `CMAKE_CXX_STANDARD 26`, and `#embed` in `src/renderer/defaultAssets/defaultAssets.h` |
| CMake | 3.28+ | With GCC, a newer CMake that knows GCC's C++26 flag (3.31 works; 3.28 doesn't) |
| Ninja | any | Generator used by the presets in `CMakePresets.json` |

Apps that only use the public headers need C++23 (`std::expected`), not C++26.

### System packages

These have to be installed; CMake finds them with `find_package`.

| What | Version | Used for |
|---|---|---|
| Vulkan headers + loader | 1.4 headers, 1.3+ loader/driver | `find_package(Vulkan 1.3)`; vk-bootstrap uses 1.4 types |
| Vulkan-Utility-Libraries | same as the headers | `vk_enum_string_helper.h` |
| glslc (shaderc) | any | Compiling the built-in and example shaders |
| GLFW | 3.4+ | Window and input |
| Vulkan validation layers | optional | Validation in Debug builds (`RENDERER_ENABLE_VALIDATION`) |

On Arch:

```sh
sudo pacman -S gcc cmake ninja vulkan-headers vulkan-icd-loader vulkan-utility-libraries shaderc glfw \
               vulkan-validation-layers
```

On Ubuntu 24.04 the distro versions are too old (GCC, CMake and the Vulkan headers). See
`scripts/release/Dockerfile.linux` for a working setup.

### Fetched by CMake

These are downloaded at configure time with `FetchContent` and pinned, so nothing needs installing. They're built
statically into `librenderer.so` and not exported, except GLM, which is in the public headers.

| Library | Version | Used for |
|---|---|---|
| [vk-bootstrap](https://github.com/charles-lunarg/vk-bootstrap) | `558b002` (main, 2026-10-07) | Instance, device and swapchain setup |
| [VulkanMemoryAllocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) | 3.3.0 | GPU memory allocation |
| [GLM](https://github.com/g-truc/glm) | 1.0.1 | Math (public API) |
| [fastgltf](https://github.com/spnda/fastgltf) | 0.9.1 | glTF loading (downloads simdjson itself) |
| [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) | 2.0.0rc13 | OBJ loading |
| [stb_image](https://github.com/nothings/stb) | `31c1ad3` | Texture loading |

### Optional tools

| What | Used for |
|---|---|
| Doxygen, Graphviz | API reference: `scripts/docs.sh` |
| Docker | Linux release build: `scripts/release/build-linux.sh` |
| MinGW-w64 GCC, llvm-lib, bubblewrap, curl, zip | Windows release build: `scripts/release/build-windows.sh` |

Each language binding has its own toolchain requirements; see `bindings/README.md`.

## Building

```sh
cmake -S . -B cmake-build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build cmake-build-debug
./cmake-build-debug/bin/VulkanRenderer
```

| Option | Default | |
|---|---|---|
| `NRE_UNSAFE_API` | `OFF` | Build `NRE::Unsafe` (`renderer_unsafe.h`): raw Vulkan/GLFW handles. Also enables the GPU tests. The `*-unsafe` presets turn it on. |
| `NRE_C_API` | `ON` | Build `libnre_c` |

Tests: `ctest --test-dir cmake-build-debug`.
