# Main methods

## addNode (node_data n)
add n as a new node to the graph.

## connect (int src, int dest, double w)
add edge from src to dest with weight w.

Note: the graph is directed, so connect(int src, int dest, double w) != connect(int dest, int src, double w).

## removeNode (int key)
remove the node with the given key (if exist) and all the edges which starts or ends at this node.

## removeEdge (int src, int dest)
remove the edge that goes from src to dest (if exist).