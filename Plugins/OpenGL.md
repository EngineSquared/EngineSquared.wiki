### Plugin Description: **PluginOpenGL**

The Plugin OpenGL is designed to provide a OpenGL-based rendering pipeline. It use modern OpenGL (version 4.2) to handle rendering tasks such as drawing text, sprites, meshes with lights and managing shaders, textures, materials, fonts and OpenGL buffers.

---

### Key Features

1. **Shader Management**:
    - Supports loading, compiling, and linking GLSL shaders (vertex and fragment shaders).
    - Provides utilities for managing shader programs, including uniform and attribute bindings.
    - Includes default shaders for meshes (`default`), text (`textDefault`) and sprites (`2DDefault`).

2. **Buffer Management**:
    - Manages OpenGL buffers for meshes, sprites, and text.
    - Supports "Handles"-type components for linking entities to OpenGL resources.

3. **Rendering Systems**:
    - Implements systems for rendering meshes, sprites, and text.
    - Supports perspective projections.
    - Handles material properties (ambient, diffuse, specular, shininess) and lighting calculations for 3D meshes.
    - Supports 2D and 3D sprite rendering with texture mapping.

4. **Camera Management**:
    - Provides a camera resource with support for perspective projections.
    - Includes utilities for camera transformations such as translation, rotation, and zooming (look at "Camera" resource).

5. **Texture Management**:
    - Supports loading and binding textures using the `stb_image` library.
    - Provides a texture manager for handling multiple textures and their bindings.

6. **Lighting**:
    - Supports multiple light sources with configurable positions and intensities.
    - Implements Phong shading for realistic lighting effects.

7. **Integration with Engine²**:
    - Use `Window`, `Input`, and `RenderingPipeline` plugins for seamless integration with the Engine² framework.
    - Provides a `Plugin` class for easy registration and binding of OpenGL systems and resources.
    - Utilizes the `RenderingPipeline` plugin for managing rendering tasks and resource loading.

8. **Debugging and Logging**:
    - Includes detailed logging for shader compilation, program linking, and OpenGL errors.

---

### Plugin Structure

The plugin is organized into several components, each responsible for a specific aspect of OpenGL rendering:

1. **Components**:
   - `Sprite`, `SpriteHandle`, `Text`, `TextHandle`, `TextureHandle`, `ShaderHandle`, `MaterialHandle`, `ModelHandle`, `FontHandle` represent the building blocks of rendering.

2. **Resources**:
   - `ShaderManager`, `TextureManager`, `GLMeshBufferManager`, `GLSpriteBufferManager`, `GLTextBufferManager`, `MaterialCache`, `FontManager` and `Camera`.

3. **Rendering scheduler layers**:
   - `Init`: Initializes OpenGL with glew and checks the version.
   - `Setup`: Sets up the camera with controls, create caches, managers and load default shaders.
   - `RenderSetup`: Sets up OpenGL states, viewport, buffers and lights.
   - `ToGPU`: Renders the entities to the GPU (Meshes, Sprites and Texts).

4. **Utilities**:
   - `Viewer`: Provides camera control and view transformations.
   - `Loader`: Handles shader compilation and linking.
   - `Material`: Represents material properties for rendering.
   - `GLMeshBuffer`, `GLSpriteBuffer`, `GLTextBuffer`: Manage OpenGL buffers for specific components.
   - `Light`: Represents light sources for the scene.
   - `Font`: Represents font resources for text rendering.
   - `Texture`: Represents texture resources for sprites and meshes.

---

### How to Use **PluginOpenGL**

Here is a simple example of how to use the Plugin OpenGL in your application:

This example demonstrates how to create a simple OpenGL application that renders a quad using the Plugin OpenGL.

```cpp
#include "OpenGL.hpp"

int main() {
    ES::Engine::Core core;

    // Register the OpenGL plugin, which will initialize OpenGL and set up the rendering pipeline
    core.AddPlugins<ES::Plugin::OpenGL::Plugin>();

    // We are going to create a quad in the scene
    using namespace glm;

    auto quad = ES::Engine::Entity(core.GetRegistry().create());

    // A quad is a 3D object with vertices, normals and indices
    ES::Plugin::Object::Component::Mesh mesh;

    mesh.vertices = {
        glm::vec3(-1, 1, 0),
        glm::vec3(1, 1, 0),
        glm::vec3(-1, -1, 0),
        glm::vec3(1, -1, 0)
    };

    mesh.normals = {
        glm::vec3(0, 0, -1),
        glm::vec3(0, 0, -1),
        glm::vec3(0, 0, -1),
        glm::vec3(0, 0, -1)
    };

    mesh.indices = {2, 0, 1, 2, 1, 3};

    // To render a mesh, it requires multiple components:
    // - Mesh: The mesh data (vertices, normals, indices)
    // - Transform: The position, rotation and scale of the mesh in the world
    // - ShaderHandle: The shader program to use for rendering
    // - MaterialHandle: The link to the material properties (ambient, diffuse, specular, shininess)
    // - ModelHandle: The link to the model (OpenGL buffer) to use for rendering

    quad.AddComponent<ES::Plugin::Object::Component::Mesh>(core, mesh);
    auto &transform = quad.AddComponent<ES::Plugin::Object::Component::Transform>(core);

    transform.position = glm::vec3(0.0f, -1.0f, 0.0f);
    transform.rotation = glm::angleAxis(glm::radians(90.f), glm::vec3(1.f, 0.f, 0.f));
    transform.scale = glm::vec3(10.0f, 10.0f, 10.0f);

    // "default" shader is the shader used for meshes which is given by the OpenGL plugin
    quad.AddComponent<ES::Plugin::OpenGL::Component::ShaderHandle>(core, ES::Plugin::OpenGL::Component::ShaderHandle("default"));
    // "default" material is the material used for meshes which is given by the OpenGL plugin. You can look at "Material" struct to see the default values.
    quad.AddComponent<ES::Plugin::OpenGL::Component::MaterialHandle>(core, ES::Plugin::OpenGL::Component::MaterialHandle("default"));
    // "floor" is a model name used to link the mesh to the OpenGL buffer. It is used only for linking so you can name it whatever you want.
    quad.AddComponent<ES::Plugin::OpenGL::Component::ModelHandle>(core, ES::Plugin::OpenGL::Component::ModelHandle("floor"));

    // Run the engine
    core.RunCore();

    return 0;
}
```