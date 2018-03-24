For testing the UWP extension we have a fork of the Vulkan samples with support for the `Triangle` example:

UWP fork: https://github.com/msiglreith/Vulkan/tree/uwp

## Building

1. Follow the build instructions from the main repository and nable the cmake variable `USE_WINDOWS_UWP`.
2. UWP doesn't support env vars, therefore we skip the Vulkan loader.
Outcomment `__declspec(dllexport)` to build a self-containing Vulkan library. (https://github.com/msiglreith/rostkatze/blob/master/deps/vulkan/vk_platform.h#L51)
3. Replace the `vulkan-1.lib` link directive in the triangle project of the generated Visual Studio solution with the built `rostkatze.lib`
4. Add `rostkatze.dll` to the triangle project and mark it as `Content`.
5. Build the triangle project.
6. Copy the `triangle.vert.spv` and `triangle.frag.spv` shaders into the output `build\bin\Debug\AppX\` directory.
7. Run it inside visual studio.