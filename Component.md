
# Component

[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSComponent.lua)

Data.
No methods or logic.
In order to force this philosophy, a ComponentDescription must be created and registered to a World in order for Components to be added to Entities.


# ComponentDescription

[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSComponentDescription.lua)

Defines the data a component has when it is created.
This class can be accessed from ECSFramework.Component

## Properties

### Data : *table*

The data injected into a Component when the Component object is created

### ComponentName : *string*

The name of this component.

### IsServerSide : *boolean*

Tags this component description to only be used in a server-side or client-side World


## Callbacks

### Create ( 'component' : *[ECSComponent]*, 'data' : *table* ) : *[ECSComponent]*

Optional whether you want to override this callback

### Initialize ( 'component' : *[ECSComponent]*, 'entity' : *[ECSEntity]* ) : *[ECSComponent]*

### Destroy ( 'component' : *[ECSComponent]* ) : *[ECSComponent]*

## Examples

### Defining a ComponentDescription

```lua
--ModuleScript

local ECSFramework = require(--[[path to Roblox ECS Framework]])
local Signal = require(--[[path to Signal]])

--Creates a new ComponentDescription; arg [1], 'name' : string, must be set!
local MyComponent = ECSFramework.Component:Extend("MyComponent")

--Sets the data for this component
MyComponent.Data = {
    Value = 0;      --double

    Signal = nil;   --Signal
}

--Overriding the Create Callback
--Optional. Here's a use case for using Create
function MyComponent:Create(component, data)
    local value = data.Value
    if type(value) ~= "number" then
        warn("Value is ")
    else
        component.Value = value
    end

    return component
end

--Overriding the Initialize Callback
--Optional. Here's a use case for using Initialize
function MyComponent:Initialize(component)
    component.Signal = Signal.new() --adds an object that cannot be copied easily, a Signal

    return component
end

--Overriding the Destroy Callback
--Optional. Here's a use case for using Destroy
function MyComponent:Destroy(component)
    component.Signal:Destroy()  --removes the Signal object
end

--returns this ComponentDescription
return MyComponent
```


[ECSComponent]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity