# Engine

If IsServer is true, then RenderStepped Systems will not be updated.

## Constructors

### ECSEngine.new ( 'config' : *ECSEngineConfiguration* )


## Properties

### World : *ECSWorld*

The World this Engine updates

# EngineConfiguration

## Constructors

### ECSEngineConfiguration.new ( [ 'name' : *string* = "WORLD", 'isServer' : *boolean* = false ] )


## Properties

### WorldName : *string*


### IsServer : *boolean*

Sets whether this is Server-Side or Client-Side.
If IsServer is true, then RenderStepped Systems will not be updated.

## Methods

### AddComponent ( 'component' : *ECSComponentDescription* ) : *void*
### AddComponents ( 'arg1', 'arg2', ..., 'argn' : *ECSComponentDescription* ) : *void*
### AddComponentsFromList ( 'componentList' : *ECSComponentDescription* [] ) : *void*

### AddSystem ( 'system' : *ECSSystem* ) : *void*
### AddSystems ( 'arg1', 'arg2', ..., 'argn' : *ECSSystem* ) : *void*
### AddSystemsFromList ( systems : *ECSSystem* [] ) : *void*

Systems will not be updated

### AddRenderSteppedSystem ( 'system' : *ECSSystem* ) : *void*
### AddRenderSteppedSystems ( 'arg1', 'arg2', ..., 'argn' : *ECSSystem* ) : *void*
### AddRenderSteppedSystemsFromList ( systems : *ECSSystem* [] ) : *void*

Systems will be updated during every RenderStepped interval
WARNING. If IsServer is true, then RenderStepped Systems will NOT be Updated!

### AddSteppedSystem ( 'system' : *ECSSystem* ) : *void*
### AddSteppedSystems ( 'arg1', 'arg2', ..., 'argn' : *ECSSystem* ) : *void*
### AddSteppedSystemsFromList ( systems : *ECSSystem* [] ) : *void*

Systems will be updated during every Steped interval

### AddHeartbeatSystem ( 'system' : *ECSSystem* ) : *void*
### AddHeartbeatSystems ( 'arg1', 'arg2', ..., 'argn' : *ECSSystem* ) : *void*
### AddHeartbeatSystemsFromList ( systems : *ECSSystem* [] ) : *void*

Systems will be updated during every Heartbeat interval