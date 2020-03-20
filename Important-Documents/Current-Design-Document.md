## Design Document
- Have 1 quadtree representation for the whole universe
    - Universe is fixed in size but it's really, really big
    - Ships are stored in the smallest quadtree node that holds their center; e.g. for a quarter the size of the whole 
universe, perfectly centered on the top-left quad, store it in the top-left region of the quadtree
    - Have sensible maximum nesting
 - Every compute node has its own quadtree **for the area it controls**
    - Compute nodes are allocated in a hierarchy from the root
    - Compute nodes manage the REST requests fully; they get the JSON/param string from clients and also send the formatted JSON responses back
    - Compute nodes manage the game loop just for the players they themselves control
- When something happens, compute nodes broadcast events **just to the nodes that could be affected** - i.e. itself and nodes up the hierarchy
     - If an event is relevant just to this node (spatially), then no event is broadcasted
     - If an event is relevant to another quad, then we notify the server instance managing that quad
     - If a ship grows too big for this quad, we go up the hierarchy
- Sharding and data storage is managed by our nodes; no need to get an external REST service or something similar
     - The event bus is managed by the root node (the node managing the quad for the whole universe), which also spins/remaps nodes to quads as needed
         - OR there should likely be a master node ("metanode") whose only job is moving ships around nodes and commissioning/decommissioning nodes
             - Say a node A has been empty (no ships in it) for 10 seconds. It can send a notification to the metanode ("hey I've been empty") and the metanode can just reassign it to a quad where it would be more needed. The metanode hence also becomes the load balancer!
