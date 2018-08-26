
[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSSystem.lua)

Can be accessed from ECSFramework.System


## Constructors

### ECSSystem:Extend ( name : *string* )

### ECSSystem.new ( name : *string* )


## Properties

### Components : *string []*

The list of names of components that an entity must have in order to be added to this system.
If it is empty, EntityAdded and EntityRemoved will not be called as no entities will be added/removed from this system 

### Entities : *[ECSEntity] []*

The list of entities added to this system

### World : *[ECSWorld]*

The World this system is registered to

### SystemName : *string*

The name of this system

### IsServerSide : *boolean*

Tags this system to only be used in a server-side or client-side World

### LockMode : *int*

Prevents entities from being added/removed while this is being updated.
See SetLockMode(), Update()

### LOCKMODE_OPEN : *const int*

Value is 0

### LOCKMODE_LOCKED : *const int*

Value is 1

### LOCKMODE_ERROR : *const int*

Value is 2

## Methods

### SetLockMode ( 'newLockMode' : *unsigned int* ) : *void*

Sets the LockMode for this system.
See LockMode


## Callbacks

### Initialize (  ) : *void*

Called when the system is initialized


### EntityAdded ( 'entity' : *ECSEntity* ) : *void*

Called when an entity is added to this system


### EntityRemoved (  ) : *void*

Called when an entity is removed from this system


### Update ( 'stepped' : *unsigned double* ) : *void*

Called whenever this system is updated.
See ECSEngineConfiguration for how to setup system updating.


## Examples

Example of creating a System.

```lua
--ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])

local MySystem = ECSFramework.System:Extend("MySystem")

--Setting the Components a Entity must have in order to be added to this system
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

--Attaching a new method to this System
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
--ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])
local ECSSystem = ECSFramework.System

local MySystem = {}
MySystem.__index = MySystem
setmetatable(MySystem, ECSSystem)


function MySystem:Update(stepped)
    --example of overriding one of the callbacks
end


function MySystem.new()
    local self = setmetatable(ECSSystem.new("MySystem"), MySystem)

    self.Components = {
        "MyComponent";
    }


    return self
end


return MySystem.new()   --returns a Singleton of this System
```

[ECSComponent]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity
[ECSWorld]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/World