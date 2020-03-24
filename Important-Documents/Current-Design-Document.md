## Design Document
A SGame server instance is distributed across multiple machines on the Internet.
Users connect to a `SArbiter` node, that acts as a load balancer and a gateway between them and the actual game servers
(the "compute nodes", instances of `SGame`).

![Overrall architecture](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/raw/master/docs/CustomerDay/Diagrams/ServerLayout.new.png)

The core idea behind the scalability of the system is distributing compute nodes across a [Quadtree](https://en.wikipedia.org/wiki/Quadtree).  
The SGame universe is a quad that is fixed in size (but enormous). It's subdivided into smaller and smaller quads in a recursive fashion;
the arbiter assigns `SGame` nodes connected to it to specific nodes in this quadtree.
Clients are redirected from the arbiter to `SGame` nodes according to which quad their ship is in.
When the arbiter receives a REST request for a particular client ship, it merely dispatches it to the SGame node that controls it;
it is the `SGame` compute nodes that do all the heavy computations required, and that sends the formatted JSON reponses back to the user.  
The system scales horizontally because, in high load situations, one can just spin up more `SGame` compute nodes and attach them to the running arbiter;
the arbiter will automatically place them in the quadtree to meet demand.
Likewise, empty (or nearly empty) compute nodes can be shut down and disconnected from the arbiter in low demand periods; the arbiter will move the ships on them to other nodes.
This is completely transparent to the user; they just see the REST API exposed by the arbiter, but don't need to know about the internals of the network.  

![A quadtree, SGame compute nodes, and ships in them](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/raw/master/docs/CustomerDay/Diagrams/Quadtree.png)

The client ships are directed towards the smallest quadtree node that holds their center; e.g., a ship a quarter the size of the whole universe that
is perfectly centered on the top-left quad would fit perfectly in the top-left child of the root quad.
Ships are seamlessly moved from compute node to compute node as they move around the universe and grow in size.
A periodic "Garbage collector" relocates ships to the nodes they should be on.

Any game action that needs to involve multiple nodes (e.g, a scanning/shooting operation with significant length) involves sending messages to multiple nodes.
To do so a fast, UDP-based event bus interconnects all nodes and the arbiter, providing internal high-speed communication.
On the other hand, if a event is relevant just to the node that received it (for instance, a ship chaning its shielding), there is no need to broadcast any event (saving on network bandwith and keeping reponse times lower).

Finally, the system has a option of persisting the gamestate of clients so that they can resume from where they left off when disconnecting.
This is implemented on top of the industry-standard [ElasticSearch](https://elastic.co) system, that has robust sharding and data reliability.



