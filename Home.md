# Here be dragons!

This is going to be a strategy game. Probably. No details yet.

Plan for the technology stack: irrlicht for rendering, protobuf for data storage and transfer, RakNet for networking.

GUI? Something lightweight and easily modifiable.


# How it should work:

## User pressed "start battle" button.
MatchManager instance is created.
  MatchManager.init() is called
  MatchManager created EntityTypeBuilder
  {
    MatchManager created one of realizations of IEntityTypeSerializer (ProtoBufEntityTypeSerializer for example), which is its child
    IEntityTypeSerializer.Deserialize(EntityTypeBuilder, stream) is called.
      IEntityTypeSerializer read information from file and built new EntityType with builder. Then returned it to the MatchManager
    MatchManager saved new EntityType to its local storage.
  } this repeated, to create all EntityTypes we need
  MatchManager created child of IEntityInstanceSerializer.
  IEntityInstanceSerializer.Deserialize(MatchManager*, stream) is called. (it creates EntityInstance and sets its initial parametrs)
  then similary to previos cicle, but now MatchManager is receiving and saving EntityInstances
### Map and initial instances are loaded

## User pressed button to build barracks in (x, y) coords with concrete worker.
User interface added task to task_list component of this concrete worker
GameTic event happend
Something (TaskListComponent(child of IComponentType)) checked all TaskListComponentInstances one by one and came to our worker.
It created event "Build barracks for red team in x, y". And deleted task from list.
This event happened.
  Different check were called: If enough minerals/space/ziggurats. If they all fifnished correctly, then MatchManager is called
    MatchManager creates required EntityInstance whith related EntityType. It returns unregistred object. 
    Then MatchManager set coords/team etc. 
    MatchManager activate and register this instance, so it now playable.
### Unit created