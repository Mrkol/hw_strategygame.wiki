# The entity system
## General
Entity is a general term for a unit, a building, a decoration, etc.
The logic tied to an entity is separated into two classes: EntityType and EntityInstance. They booth are a shell for parts they consist of: IComponentType and IComponentInstance respectively, whose derived classes will be the meat of each unit.  All instance-independent functional will be stored in classes derived from IComponentType, one of them being the string ID of this entity/component, whilst the per-instance data will be stored in the IComponentInstance. An EntityInstance will therefore have a map from component type's ID (string) to IComponentInstance pointers, and EntityType a mapping from string to IComponentType pointers respectively. An IComponentType's derived class should be able to produce IComponentInstances (pointers of the interface's type that actually point to a derived class), while an
EntityType should be able to produce EntityInstances with respective component instances initialized by respective component types. 

EntityTypes can be produced only in a single way: with an EntityTypeBuilder, which has the following methods: void StartCreating(string id), void AddComponent(string componentnId), EntityType_ptr FinishCreating(). Their functionality is implied by their names, AddComponent being the most non-trivial of three. AddComponent should handle component dependencies if such are ever implemented and one of two IComponentTypeBehaviors: single object which every instance points to or several per-entity-type instances, to which respective entity instances' component instances point to.


## Component
### CoordinateComponent
float x, y
The position of this entity on the map. Not all entities need one because an entity might be a global object such as a weather object or a sky dome object.

### MovementComponent
float speed
float rotationSpeed
Information about this entity's movement behavior.

### DirectionComponent
float angle
The direction this entity is pointing to.

### TeamAlignmentComponent
uint number
The number of the team this entity belongs to.

### HitboxComponent
The bounding box of this unit (flat AABB probably).

### HealthComponent
uint current
uint max
uint regenRate

### TaskListComponent
A big part of the gameplay. Stores the list of tasks this unit has to do.
TODO: separate page for the task system.