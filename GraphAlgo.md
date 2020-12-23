# Main methods

## isConnected()
This method uses BFS algorithm and will return true iff the graph is connected.

A graph is connected if every pair of vertices in the graph is connected.
This means that there is a path between every pair of vertices.


## shortestPathDist (int src, int dest)
This method uses BFS algorithm and returns the distance of the shortest path between the source node to the dest node.

## shortestPath (int src, int dest) 
This method uses BFS algorithm and finds the shortest path and returns a list of all the nodes that the path is going throgh from src to dest.

## save (String file)
Graph object serialization (to JSON file)

## load (String file)
Graph object deserialization (from JSON file)