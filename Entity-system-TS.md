# The entity system
## General
Entity is a general term for a unit, a building, a decoration, etc. An "entity" consists of two entirely different parts: an entity type and entity instances. The type serves as a factory to build instances, and can be serialized to a file. The instances are what represents a concrete ingame entity. EntityTypes consist of components, which are pairs of an instance-class and a factory-class as well. 

There probably will be an EntityTypeBuilder, that will add different components to a builder on demand, even several at once: an addStandardUnitComponents method to init the EntityType with all the required jazz to be a unit: a health bar, stats, abilities, etc. It'll register entity types in a global registry for ease of access as well.

An EntityType serializer and deserializer are to be written. TODO: choose a format to use. Components might have non-trivial dependencies between them: it doesn't make any sense to have an AI component in a decoration that doesn't have either an attack nor a health bar. Those dependencies will be enforced by the EntityTypeBuilder, which will throw exceptions of any are not satisfied. It'll also throw if a component is added twice. The graph of dependencies will have to be resolved somehow. Also, all components need to be registered in a registry too, so that they can be accessed by an integer id from instances. 

TODO: consider custom components.


## Technical details
### Component
* CoordinateComponent (position on the map)
* ScaleComponent (enables standardized stretching and scaling)
* OrientationComponent (enables rotation)
* TintComponent (enables standardized coloring)
* TeamAlignmentComponent (makes a unit belong to a certain team)
* VisualComponent (gives the entity a model or something)
* SelectionComponent (makes this unit selectable)
* BarComponent (health, mana, etc)
* StatComponent (attack, agi/int/str, defence, etc)
* LevelingComponent (enables an entity to receive experience)
* AbilitiesComponent (enables any kind of control of this entity)
* AIComponent (allows the unit to pathfind and autoattack)

A component has to be able to produce instances. Some events will probably be dealt with by these classes. Should be accessible through the registry by a string id.

### Component instance
A small structure with the bare minimum of data needed.
TODO: consider using a custom allocator for efficient access to component instances. 

### Entity type
Has to be able to produce instances. Will be a singleton. Will probably handle some global things like events for this type of unit or something. Should be accessible through the registry by a string id.

### Entity instance
Probably just a vector of pointers, where an index points to a component of type 