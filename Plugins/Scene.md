# Scene Plugin

The Scene plugin is responsible for managing multiple scenes in a game.

## Scene management

The scene plugin provides the following functions to manipulate them:
- `SetNextScene`: Update the target scene to the provided scene name.
- `Update`: Unload the current scene and load the next one.
- `RegisterScene`: Register a scene by providing a name.

## Scene class

A scene class must inherit the `AScene` class, like the class constructor. Accessing the _onCreate and _onDestroy functions allow handling specific use case when the scene gets loaded and unloaded.

The minimum required architecture to define a scene is the following:
```cpp
class exampleScene : public ES::Plugin::Scene::Utils::AScene {
    public:
        exampleScene() : ES::Plugin::Scene::Utils::AScene() {}

    protected:
        void _onCreate(ES::Engine::Core &core) final
        {
        }
        
        void _onDestroy(ES::Engine::Core &core) final
        {
        }

    private:
};
```

A new scene can be registered by providing the newly created scene class and calling the `RegisterScene` function like so:
```cpp
core.GetResource<ES::Plugin::Scene::Resource::SceneManager>().RegisterScene<exampleScene>("exampleSceneName");
```
In order to change the current scene, the `SetNextScene` must be called on a valid scene name already registered:
```cpp
core.GetResource<ES::Plugin::Scene::Resource::SceneManager>().SetNextScene("anotherExampleSceneName");
```
Each scene needs to be updated at each frames, which can be achieved by calling the `Update` function provided by the plugin:
```cpp
core.RegisterSystem<ES::Engine::Scheduler::Update>(ES::Plugin::Scene::System::UpdateScene);
```