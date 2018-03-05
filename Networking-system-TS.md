### The networking system

TODO: everything.

Definitely a master-slave, server-client model. Most of the game's behavior can be triggered either by a local event, or by a remote event that was triggered by the server. Also, as units generally move in straight lines, a simple inter-synchronization linear interpolation will probably do just fine. All the scripts will probably run exclusively on the server, yet be able to heavily influence the clients.