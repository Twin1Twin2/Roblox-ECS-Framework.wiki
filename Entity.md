# Entity

Must be created through a [World][ECSWorld].

Ways of creating an entity:

- [ECSWorld:CreateEntity()][ECSWorld]
- [ECSWorld:CreateEntitiesFromInstance()][ECSWorld]
- [ECSWorld:CreateEntitiesFromResource()][ECSWorld]


## Properties

### Instance

#### Type
    - *[Instance]*

The Roblox Instance attached to this class.
Every entity has an Instance by default. The default Instance is an empty Model

### World : *[ECSWorld]*

#### Type
    - *[ECSWorld]*

The world this entity is registerd to


## Methods

### HasComponent

#### Returns:
    - *boolean*

#### Arguments:
    1. 'componentName' : *string*

Returns whether an entity has a certain component with the name 'componentName'

### HasComponents

#### Returns:
    - *boolean*

#### Arguments:
    1. ... : *string*

    1. componentNames : *string []*


Returns whether an entity has all the components in a list.
An array/table of strings can be passed as the first argument and it will iterate through that list.

### GetComponent 

Returns: 
    - *[ECSComponent]*

Arguments:
    1. 'componentName' : *string* 

Returns the component data that is attached to this entity with the name 'componentName'

### ContainsInstance 

#### Returns:
    - *boolean*

#### Arguments:
    1. 'instance' : *[Instance]*

Returns whether the instance attached to this entity is or is the ancestor of *Instance* 'instance'

### RemoveSelf (  )

#### Returns:
    - void

#### Arguments:
    *None*

Removes this entity from the world.
Similar to [ECSWorld]:RemoveEntity( 'entity' : *ECSEntity* )


[ECSComponent]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity
[ECSWorld]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/World

[Instance]: http://robloxdev.com/api-reference/class/Instance