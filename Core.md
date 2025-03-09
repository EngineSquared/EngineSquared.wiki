# Engine² Core main functionalities

Engine² is based on a ECS architecture, which means that the main functionalities are based on the Entity, Component and System pattern. This pattern is used to separate the data from the logic, making the code more modular and easier to maintain. We additionally use the Resource pattern to store data that is unique, heavy, shared between multiple entities or not related to any entity at all.

We will assume that you already know what ECS is and how it works, if you don't, you can read more about it [here](https://en.wikipedia.org/wiki/Entity_component_system).

In this section, we will cover the main functionalities of the Engine² Core, which are the Entity, Component and System structures / classes / patterns.

## Core

The Core is the heart of Engine², it is responsible for storing components, systems and resources.

## Entity

The Entity is a concept (which represent an ID) AND, in Engine², a class that contains a bunch of utility functions to manage components.

Destroying an entity will not touch components or resources in Core in any way.

### Manipulating Components of an Entity

We will consider this code for the examples:

```cpp
struct Position
{
    float x, y;
}

Core core;
Entity entity = core.createEntity();
```

#### Adding a Component

```cpp
entity.AddComponent<Position>(core, 10.0f, 20.0f);
```

#### Adding a component uniquely if it doesn't exist

```cpp
entity.AddComponentIfNotExists<Position>(core, 10.0f, 20.0f);
```

#### Adding a temporary component

```cpp
entity.AddTemporaryComponent<Position>(core);
```

#### Removing a Component

```cpp
entity.RemoveComponent<Position>(core);
```

#### Checking if multiple components exist (or one)

```cpp
if (entity.HasComponents<Position, Rotation>(core))
{
    // Do something
}
```