
# Component

[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSComponent.lua)

Data.
*No* (minimal) methods or logic.
In order to force this philosophy, a ComponentDescription must be created and registered to a World in order for Components to be added to Entities.


# ComponentDescription

[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSComponentDescription.lua)

Defines the data a component has when it is created.
This class can be accessed through ECSFramework.Component

### Instances as Component data values

It is recommended that, for objects such as Instances, you set it's default value to 0 instead of nil.
Otherwise, for objects that are initialized with the component, you can use nil.

*Example*
```lua
ComponentDesc.Data = {
    Instance = 0;       -- Instance
    LuaClass = nil;     -- Lua Class
}
```


## Constructors

### ECSComponentDescription:Extend()

#### Arguments
1. 'name' : *string*

It is recommended that you use this as a means of extending ComponentDescription

### ECSComponentDescription.new()

#### Arguments
1. 'name' : *string*

It is NOT recommended that you use this as a means of extending ComponentDescription

## Properties

### Data
#### Type:
- *table*

The data injected into a Component when the Component object is created

### ComponentName

#### Type:
- *string*

The name of this component.

### IsServerSide

#### Type:
- *boolean*

Tags this component description to only be used in a server-side or client-side World


## Methods

### MergeComponentWithData ()
*Static*

#### Returns:
1. *[ECSComponent]*

#### Arguments:
1. 'component' : *[ECSComponent]*
2. 'data' : *table*


## Callbacks

### Create ()

#### Returns:
1. *[ECSComponent]*

#### Arguments:
1. 'component' : *[ECSComponent]*
2. 'data' : *table*

Optional whether you want to override this callback

### Initialize ()

#### Returns:
1. *[ECSComponent]*

#### Arguments:
1. 'component' : *[ECSComponent]*
2. 'entity' : *[ECSEntity]*

### DestroyComponent ()

#### Returns:
0. *void*

#### Arguments:
1. 'component' : *[ECSComponent]* 

## Examples

### Defining a ComponentDescription

```lua
-- ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])
local Signal = require(--[[path to Signal]])

-- Creates a new ComponentDescription class to be extended
-- arg [1], 'name' : string, must be passed!
local MyComponent = ECSFramework.Component:Extend("MyComponent")

-- Sets the data for this component
MyComponent.Data = {
    Value = 0.0;    -- double
    Instance = 0;   -- Instance; Recommended default value for this type

    Signal = nil;   -- Signal
}

-- Overriding the Create Callback
-- Optional. Here's a use case for using Create
function MyComponent:Create(component, data)
    local value = data.Value

    if type(value) ~= "number" then
        warn("Value is not a number!")
    else
        component.Value = value
    end

    component.Instance = data.Instance

    return component
end

-- Overriding the Initialize Callback
-- Optional. Here's a use case for using Initialize
function MyComponent:Initialize(component)
    component.Signal = Signal.new() -- adds an object that cannot be copied easily

    return component
end

-- Overriding the Destroy Callback
-- Optional. Here's a use case for using Destroy
function MyComponent:DestroyComponent(component)
    component.Signal:Destroy()      -- removes the Signal object
end

-- returns this ComponentDescription
return MyComponent
```


[ECSComponent]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity