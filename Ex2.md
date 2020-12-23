# init
Init the game - sets the arena and the frame of the game, load a graph and get the pokémons from the server, put the agents in a strategic location and then update the edges.

# getTarget
This method search the node with the shortest path from the agent node to each of the src node of the pokémon's edge, and then set this pokémon as the next target of each agent.
If there is an agent on his way to catch this pokémon, this method will choose the next pokémon with the shortest path.

# nextNode
This method finds the next node that the agent should continue towords the pokémon, the fastest he can by the shortest path.

# moveAgents
This method moves the agents on the graph. Updating the agents and the pokémons in the game and moving the agents towards their targets.

# run
This method run the game.
### **_Good luck!_**

