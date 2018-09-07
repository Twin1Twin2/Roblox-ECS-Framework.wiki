
[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSSystem.lua)

Can be accessed from ECSFramework.System


## Constructors

### ECSSystem:Extend()

#### Arguments
1. name : *string*

### ECSSystem.new()

#### Arguments
1. name : *string*


## Properties

### Components

#### Type:
- *string []*

The list of names of components that an entity must have in order to be added to this system.
If it is empty, EntityAdded and EntityRemoved will not be called as no entities will be added/removed from this system 

### Entities

#### Type:
- *[ECSEntity] []*

The list of entities added to this system

### World

#### Type:
- *[ECSWorld]*

The World this system is registered to

### SystemName

#### Type:
- *string*

The name of this system

### IsServerSide

#### Type:
- *boolean*

Tags this system to only be used in a server-side or client-side World

### LockMode

#### Type
- *int*

Prevents entities from being added/removed while this is being updated.
See SetLockMode(), Update()

### LOCKMODE_OPEN
*static*
#### Type
- *const int*

Value is 0

### LOCKMODE_LOCKED
*static*
#### Type
- *const int*

Value is 1

### LOCKMODE_ERROR
*static*
#### Type
- *const int*

Value is 2

## Methods

### SetLockMode

#### Returns:
0. *void*

#### Arguments:
1. 'newLockMode' : *unsigned int*

Sets the LockMode for this system.
See LockMode


## Callbacks

### Initialize ()

#### Returns:
0. *void*

#### Arguments:
0. *None*

Called when the system is initialized


### EntityAdded ()

#### Returns:
0. *void*

#### Arguments:
1. 'entity' : *ECSEntity*

Called when an entity is added to this system


### EntityRemoved ()

#### Returns:
0. *void*

#### Arguments:
0. *None*

Called when an entity is removed from this system


### Update ()

#### Returns:
0. *void*

#### Arguments:
1. 'stepped' : *unsigned double*

Called whenever this system is updated.
See ECSEngineConfiguration for how to setup system updating.


## Examples

Example of creating a System.

```lua
-- ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])

local MySystem = ECSFramework.System:Extend("MySystem")

-- Setting the Components a Entity must have in order to be added to this system
MySystem.Components = {
    "MyComponent";
}


function MySystem:Intialize()
    print("MySystem was initialized in world " .. self.World.WorldName .. "!")
end


function MySystem:EntityAdded(entity)
    local myComponent = entity:GetComponent("MyComponent")
    local value = myComponent.Value

    print("Entity was added! Value =", value)
end


function MySystem:EntityRemoved(entity)
    local myComponent = entity:GetComponent("MyComponent")
    local value = myComponent.Value

    print("Entity was removed! Value =", value)
end

-- Attaching a new method to this System
function MySystem:UpdateEntity(entity, stepped)
    local myComponent = entity:GetComponent("MyComponent")
    local value = myComponent.Value

    myComponent.Value = value + 1
end


function MySystem:Update(stepped)
    for _, entity in pairs(self.Entities) do
        self:UpdateEntity(entity, stepped)
    end
end


return MySystem
```

You can also create a System by extending it using inheritance.

```lua
-- ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])
local ECSSystem = ECSFramework.System

local MySystem = {}
MySystem.__index = MySystem
setmetatable(MySystem, ECSSystem)

-- Example of overriding one of the callbacks
function MySystem:Update(stepped)
    -- body
end


function MySystem.new()
    local self = setmetatable(ECSSystem.new("MySystem"), MySystem)

    self.Components = {
        "MyComponent";
    }


    return self
end


return MySystem.new()   -- returns a Singleton of this System
```

[ECSComponent]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity
[ECSWorld]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/World