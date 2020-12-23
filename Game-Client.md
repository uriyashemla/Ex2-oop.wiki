## Arena

This class represents all the charecters in the game.
A multi agents Arena, which move on a graph and grabs Pokemons.

In this class, we use updateEdge method to update the location of the pokemon.

Also, you'll find the methods: 
`setPokemons`, `setAgents`, `getPokemons`, `getAgents`, `setGraph` and `getGraph`.

##  Agent
This class represent the agents.

In this class, you'll find the methods:

`update`- that update the agents. 

`getSrcNode`, `setMoney`, `getLocation` and more.

## Pokemon
This class represents the pokemons.

In this class, you'll find the methods:

`get_edge`, `set_edge`, `getLocation`, `getValue` and more.

## Frame
This class represents the frame of the game. A GUI class to present a game on a graph. 
In this class, we use `initFrame` method, which initialize the frame of the game.

## Panel
An inner frame that running every graphic object.

In this class, you'll find the methods:

`paint`- that paints all the graphics contexts.

`drawGraph`- that draws the graph (nodes and edges) on the panel.

`drawPokemons` - that draws the pokemons in their location on the panel.

`drawAgents` - that draws the agents in their location on the panel.

`updatePanel` and more.

## Login
This class represents the login system of the game, where you enter your ID and a level.




