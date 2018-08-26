
[Source](https://github.com/Twin1Twin2/Roblox-ECS-Framework/blob/master/src/ECSWorld.lua)


## Properties

### Name : *string*


## Methods

### GetEntityFromInstance ( instance : *[Instance]* ) : *[ECSEntity]*

### GetEntityContainingInstance ( instance : *[Instance]* ) : *[ECSEntity]*

### WaitForEntityWithInstance ( instance : *[Instance]* [, maxWaitTime : *unsigned double* ] ) : *[ECSEntity]*

### CreateEntity ( 'instance' : *Instance*, componentList : *table* [ , 'isServerSideEntity' : *boolean* = false ] )

### CreateEntitiesFromInstance ( 'instance' : *Instance*, 'data' : *table* [, 'isServerSideEntity' : *boolean* = false ] )

### CreateEntitiesFromResource ( 'resource' : *[ECSRobloxResource]*/*string*, 'data' : *table* [ , 'isServerSideEntity' : *boolean* = false ] ) : *[Instance]*, *[ECSEntity]* [], *[ECSEntity]*

### RemoveEntity ( entity : *[ECSEntity]* ) : *void*

### AddComponentsToEntity ( entity : *[ECSEntity]*, componentList : *string* [] ) : *void*

### RemoveComponentsFromEntity ( entity : *[ECSEntity]*, componentList : *string* [] ) : *void*


### RegisterComponent ( 'component' : *[ECSComponentDescription]* )
### RegisterComponents
### RegisterComponentsFromList ( 'components' : *[ECSComponentDescription]* [] )


### GetSystem ( 'systemName' : *string* )

### InitializeSystems (  )

### RegisterSystem ( 'system' : *[ECSSystem]* )
### RegisterSystems
### RegisterSystemsFromList ( 'systems' : *[ECSSystem]* [] )

### GetResource ( 'resourceName' : *string* )

### GetResourceFromObject ( resource : *[ECSRobloxResource]*/*string* ) : *[ECSRobloxResource]*

### RegisterResource ( resource : *[ECSRobloxResource]* ) : *void*


### IsPlayerReady ( 'player' : *[Player]* ) : *boolean*


### Ready (  ) : *void*


## Signals

### OnPlayerReady ( 'player' : *[Player]* )


[ECSEntity]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Entity
[ECSComponentDescription]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Component
[ECSSystem]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/System
[ECSRobloxResource]: https://github.com/Twin1Twin2/Roblox-ECS-Framework/wiki/Resource

[Instance]: http://robloxdev.com/api-reference/class/Instance
[Player]: http://robloxdev.com/api-reference/class/Player