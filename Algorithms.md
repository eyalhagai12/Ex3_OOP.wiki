# Dijkstra Algorithm  

This algorithm solves the problem of finding the lightest from one node to another a weighted graph.  
In this project, the algorithm is used by the functions CenterPoint and shortest_path.  
The algorithm as described in Wikipedia:  

```
function Dijkstra(Graph, source):

    create vertex set Q

    for each vertex v in Graph:             // Initialization
        dist[v] ← INFINITY                  // Unknown distance from source to v
        prev[v] ← UNDEFINED                 // Previous node in optimal path from source
        add v to Q                          // All nodes initially in Q (unvisited nodes)

    dist[source] ← 0                        // Distance from source to source
    
    while Q is not empty:
        u ← vertex in Q with min dist[u]    // Node with the least distance will be selected first
        remove u from Q 
        
        for each neighbor v of u:           // where v is still in Q.
            alt ← dist[u] + length(u, v)
            if alt < dist[v]:               // A shorter path to v has been found
                dist[v] ← alt 
                prev[v] ← u 

    return dist[], prev[]
```

# Shortest Path  

Given two nodes, source and destination, This algorithm solves the problem of finding the shortest path between the two.  
In this project, the algorithm returns the path from the source to the destination and the weight of the path.
In order to do that, we have to use the Dijkstra algorithm.  
In addition to weighting all nodes, the algoritm sets each node's predecessor (the previous node in the shortest path).  
Thus, we can restore the shortest path by going to each node's predecessor from destination to source.  
```
shortest_path(source, destination):
        
    dijkstra(Graph, source)
    path = make_shortest_list(destination)
        
    return destination.weight, path

make_shortest_list(destination):
    
    list = new List
    parent = destination.predecessor
    
    while parent is not UNDEFINED:
        x.addFirst(parent.id)
        parent = parent.predecessor
    
    if destination.weight is not INFINITY:
        x.addLast(destination.id)
    
    return list
```

# Traveling Saleman Problem

Given a list of nodes (cities), the algorithm searches for the shortest route going through the all the given nodes.
This function returns a list of the id's of the nodes (representing the path, each node in index i is connected to the node in index i + 1 and the node in index i - 1).
in this algorithm we choose an arbitrary node, and find the closest node to it that is also in the list of given nodes (cities) using djikstra, then we find the shortest path between them. this we do with all unvisited nodes in the list of given nodes (cities), thus because the shortest path between a subset of nodes is comprised of the shortest paths between every two adjacent cities (by adjacent we mean closest out of the other cities) the path we get is almost optimal (depends on the starting node)

```
tsp(cities):
    create empty set result
    best_node <- cities[0]
    total_distance <- 0

    while best_node is not Null:
        reset all the nodes weights in the graph
        closest_node, dist <- closest node to current best node using djikstra (dist is the distance to that node)
        path <- best path from best_node to closest node using shortest path
        add all nodes in path to result
        total_distance += dist

    return result, total_distance
```