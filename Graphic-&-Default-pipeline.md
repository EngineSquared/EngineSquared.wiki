# Graphic & Default pipeline Plugins

## Table of Contents
- [Description](#description)
- [Architecture](#architecture)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Examples](#examples)
- [Technical Details](#technical-details)
- [License](#license)

---

## Description

The **Graphic & Default Pipeline** is the core rendering plugins of EngineSquared, providing a modern, deferred rendering pipeline built on **WebGPU** (via wgpu-native). This powerful plugin architecture delivers hardware-accelerated graphics with support for advanced lighting, shadow mapping, and material systems.

### Key Features

- **Deferred Rendering Pipeline** — Multi-pass rendering with G-Buffer for optimized lighting calculations
- **WebGPU Backend** — Cross-platform GPU API supporting Vulkan, Metal, and DirectX 12
- **Advanced Lighting System** — Support for ambient, point, and directional lights with shadow mapping
- **Flexible Material System** — PBR-ready materials with texture support
- **Render Graph Architecture** — Declarative, dependency-driven render pass execution
- **3D Rendering** — Full 3D mesh rendering with transform hierarchies and camera systems

The pipeline consists of two main components:

1. **Graphic Plugin** (`PluginGraphic`) — Low-level graphics abstraction providing WebGPU context, shaders, textures, buffers, and render graph infrastructure
2. **Default Pipeline Plugin** (`PluginDefaultPipeline`) — High-level rendering implementation with deferred shading, shadow mapping, and GPU-side component management

---

## Architecture

### Pipeline Stages

The rendering system integrates with EngineSquared's **RenderingPipeline** scheduler, executing in the following stages:

#### Startup Pipeline
- **Init** — Initialize graphics libraries (GLFW, WebGPU context)
- **Setup** — Configure graphics settings, create render graph, initialize default materials and lights
- **Startup** — User-defined initialization code

#### Update Pipeline (Per Frame)
- **PreUpdate** — Handle input events (mouse, keyboard)
- **Update** — User game logic
- **RenderSetup** — Clear buffers, setup camera
- **Preparation** — Update GPU buffers (transforms, cameras, materials, meshes, lights)
- **CommandCreation** — Execute render graph, record GPU commands
- **ToGPU** — Transfer data to GPU
- **Draw** — Present frame to screen
- **Presentation** — Swap buffers

### Rendering Architecture

The default pipeline implements a **deferred rendering** approach.
Here is a picture of it:

<p align="center">
<img width="80%" alt="WebGPUGraphicPipeline" src="https://github.com/user-attachments/assets/2e1d3516-f353-4e7b-af5a-9685adca4504" />
</p>

This picture can be outdated, so here is a link to the original draw.io: [link](https://drive.google.com/file/d/1TwWL5Q_Q03umDUmG7DrskQyQ7PREtKeD/view?usp=sharing)

### Component Architecture

The system uses an Entity-Component-System (ECS) pattern with GPU-mirrored components:

**CPU-Side Components:**
- `Object::Component::Transform` — Position, rotation, scale
- `Object::Component::Camera` — View and projection matrices
- `Object::Component::Mesh` — Vertex and index data
- `Object::Component::Material` — Material properties and textures
- `Object::Component::DirectionalLight` — Directional light properties
- `Object::Component::PointLight` — Point light properties

**GPU-Side Components:**
- `Component::GPUTransform` — Model and normal matrices
- `Component::GPUCamera` — Camera data in GPU format
- `Component::GPUMesh` — Vertex and index buffers
- `Component::GPUMaterial` — Material uniform buffers
- `Component::GPUDirectionalLight` — Light data for shadow mapping
- `Component::GPUPointLight` — Point light data
> [!IMPORTANT]
> Most of the GPU-Side components are automatically handled by the plugins itself so you should avoid manipulating it. If you don't know if you have to manipulate it or not you can either check examples or directly contact one of the @coreTeam.
---

## Dependencies

### External Dependencies (xmake packages)

| Package         | Version      | Purpose                                |
|-----------------|--------------|----------------------------------------|
| `wgpu-native`   | ^24.0.0      | WebGPU implementation                  |
| `glfw`          | 3.4          | Cross-platform windowing               |
| `glfw3webgpu`   | 1.3.0-alpha  | GLFW to WebGPU surface bridge          |
| `glm`           | 1.0.1        | OpenGL Mathematics (vectors, matrices) |
| `entt`          | 3.15.0       | Entity-Component-System framework      |
| `spdlog`        | 1.16.0       | Fast C++ logging library               | 
| `stb`           | 2025.03.14   | Image loading (stb_image)              | 
| `lodepng`       | 2025.05.06   | PNG encoding/decoding                  |
| `tinyobjloader` | 2.0.0rc13    | Wavefront OBJ file loader              |

### Engine Dependencies

- **EngineSquaredCore** — Core engine and scheduling system
- **PluginObject** — Entity and component definitions
- **PluginRenderingPipeline** — Rendering stage scheduler
- **PluginWindow** — Window creation and management
- **PluginEvent** — Event system for input handling
- **UtilsLog** — Logging utilities

### Plugin Dependencies

The Default Pipeline requires:
- `RenderingPipeline::Plugin` — Provides rendering stages
- `Graphic::Plugin` — Provides graphics backend

---

## Installation

### Prerequisites

- **C++20 compatible compiler** (MSVC, GCC, Clang)
- **Xmake** build system ([install guide](https://xmake.io/#/getting_started/installation))

### Build from Source

1. **Clone the repository:**
   ```bash
   git clone https://github.com/EngineSquared/EngineSquared.git
   cd EngineSquared
   ```

2. **Install dependencies automatically:**
   ```bash
   xmake build -y
   ```
   
   Or manually install dependencies:
   ```bash
   xmake config
   xmake build
   ```

3. **Build specific plugins:**
   ```bash
   xmake build PluginGraphic
   xmake build PluginDefaultPipeline
   ```

4. **Run tests:**
   ```bash
   xmake test -y
   ```

## Configuration

### Graphics Settings

Configure the graphics backend via the `Graphic::Resource::GraphicSettings` resource:

```cpp
core.RegisterSystem<RenderingPipeline::Init>([](Engine::Core &core) {
    auto &settings = core.GetResource<Graphic::Resource::GraphicSettings>();
    
    // Set window system (GLFW, None for headless)
    settings.SetWindowSystem(Graphic::Resource::WindowSystem::GLFW);
    
    // Configure device limits
    // (limits are set automatically based on device capabilities)
});
```

### Render Graph Configuration

The default 3D render graph is created automatically in `System::Create3DGraph()`. To customize:

```cpp
// Create custom render graph
auto &renderGraphContainer = core.GetResource<Graphic::Resource::RenderGraphContainer>();
auto customGraph = std::make_unique<Graphic::Resource::RenderGraph>();

// Add custom passes
// ... configure passes ...

renderGraphContainer.SetDefault(std::move(customGraph));
```

### Shader Configuration

Shaders are written in **WGSL** (WebGPU Shading Language). The default pipeline includes:

- **G-Buffer Shader** (`GBUFFER_SHADER_NAME`) — Geometry pass vertex and fragment shaders
- **Shadow Shader** (`SHADOW_SHADER_NAME`) — Shadow map generation
- **Deferred Shader** (`DEFERRED_SHADER_NAME`) — Lighting pass

Custom shaders can be registered:

```cpp
auto &shaderContainer = core.GetResource<Graphic::Resource::ShaderContainer>();

Graphic::Resource::ShaderDescriptor descriptor;
descriptor.setShader(shaderSource)
    .setName("MyCustomShader")
    .setVertexEntryPoint("vs_main")
    .setFragmentEntryPoint("fs_main")
    .addBindGroupLayout(/* ... */);

auto shader = Graphic::Resource::Shader::Create(graphicContext, descriptor);
shaderContainer.Add("MyCustomShader", std::move(shader));
```

---

## Examples

### Example 1: Basic Graphics

Link: [graphic_usage](https://github.com/EngineSquared/EngineSquared/blob/main/examples/graphic_usage/src/main.cpp)

See `examples/graphic_usage` for a minimal graphics example:

```bash
xmake f --graphic_usage=y
xmake run -y GraphicUsage
```

### Example 2: Lighting

Link: [graphic_light_usage](https://github.com/EngineSquared/EngineSquared/blob/main/examples/graphic_light_usage/src/main.cpp)

See `examples/graphic_light_usage` for lighting examples:

```bash
xmake f --graphic_light_usage=y
xmake run -y GraphicLightUsage
```

### Example 3: Materials

Link: [graphic_material_usage](https://github.com/EngineSquared/EngineSquared/blob/main/examples/graphic_material_usage/src/main.cpp)

See `examples/graphic_material_usage` for material examples:

```bash
xmake f --graphic_material_usage=y
xmake run -y GraphicMaterialUsage
```

---

## Technical Details

### G-Buffer Layout

The G-Buffer pass outputs the following textures:

| Attachment | Format                  | Content                    |
|------------|-------------------------|----------------------------|
| Normal     | `RGBA8Unorm`            | World-space normals (RGB)  |
| Albedo     | `RGBA8Unorm`            | Base color + alpha         |
| Depth      | `Depth32Float`          | Depth buffer               |

### Shadow Mapping

- **Technique:** Shadow mapping with Percentage-Closer Filtering (PCF)
- **Resolution:** 2048×2048 per directional light
- **Format:** `Depth32Float`
- **Filtering:** 5×5 PCF kernel for soft shadows
- **Max Lights:** Up to 64 directional lights with shadows

### Shader Bindings

#### G-Buffer Pass

```wgsl
@group(0) @binding(0) var<uniform> camera: Camera;          // Camera matrices
@group(1) @binding(0) var<uniform> object: Object;          // Model matrices
@group(2) @binding(0) var<uniform> material: Material;      // Material properties
@group(2) @binding(1) var texture: texture_2d<f32>;         // Albedo texture
@group(2) @binding(2) var textureSampler: sampler;          // Texture sampler
```

#### Deferred Lighting Pass

```wgsl
@group(0) @binding(0) var<uniform> camera: Camera;
@group(1) @binding(0) var gBufferNormal: texture_2d<f32>;
@group(1) @binding(1) var gBufferAlbedo: texture_2d<f32>;
@group(1) @binding(2) var gBufferDepth: texture_2d<f32>;
@group(2) @binding(0) var<uniform> ambientLight: AmbientLight;
@group(2) @binding(1) var<uniform> pointLights: PointLightsData;
@group(2) @binding(2) var<uniform> directionalLights: DirectionalLightsData;
@group(2) @binding(3) var lightsDirectionalTextures: texture_depth_2d_array;
@group(2) @binding(4) var lightsDirectionalTextureSampler: sampler_comparison;
```

### Performance Considerations

- **Deferred Rendering:** Scales well with many lights (64 point lights + 64 directional lights supported)
- **Shadow Maps:** PCF filtering adds cost; reduce kernel size or resolution if needed
- **GPU Buffers:** Components are automatically synchronized between CPU and GPU
- **Render Graph:** Passes are executed in topological order based on dependencies

### Validation

The system includes comprehensive validation:

```cpp
// Shader validation
auto validations = shaderDescriptor.validate();
for (const auto &validation : validations) {
    if (validation.severity == Graphic::Utils::ValidationError::Severity::Error) {
        Log::Error(validation.message);
    }
}

// Render pass validation
auto passValidations = renderPass.validate(core);
```

---

## License

**EngineSquared** is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2026 EngineSquared

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

For more information, see the [full license](https://github.com/EngineSquared/EngineSquared/blob/main/LICENSE).

---

## Additional Resources

- **Main Repository:** [EngineSquared/EngineSquared](https://github.com/EngineSquared/EngineSquared)
- **Documentation:** Build with `doxygen Doxyfile.cfg`
- **Examples:** See `examples/` directory
- **Issues:** [GitHub Issues](https://github.com/EngineSquared/EngineSquared/issues)
- **WebGPU Spec:** [WebGPU Specification](https://www.w3.org/TR/webgpu/)
- **WGSL Spec:** [WGSL Specification](https://www.w3.org/TR/WGSL/)

---

**Last Updated:** February 2026
**Version:** commit hash: 15db25a2f83f1e1cbd5a72652e34c6d822ddff7a