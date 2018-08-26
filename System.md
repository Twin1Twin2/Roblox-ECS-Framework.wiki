# ECSSystem

## Properties

### Components : *string* []

The list of names of components that an entity must have in order to be added to this system.

### Entities : *ECSEntities* []

The list of entities added to this system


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

