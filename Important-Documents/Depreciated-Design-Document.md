## Game Design Decision

- Kill-stealing enabled; the final person to shoot and kill a spaceship is the one getting the points
- Use [ElasticSearch Shapes](https://www.elastic.co/guide/en/elasticsearch/reference/current/shape.html) to handle broadphase collision for shooting/scanning; refine this broadphase collision in the compute nodes
   - Spaceship bounding circles are stored as octagons on ElasticSearch to get initial collision detection;  
     Scanning/shooting viewcones are sent to ElasticSearch as simple triangles
   - The compute node gets the broadphase octagon/triangle collision results from ElasticSearch directly;
     It then does narrowphase circle/viewcone intersections by itself (by checking `length(viewCenter - targetCenter) + targetRadius <= viewDistance`)
   - **ElasticSearch has authority on what spaceships get hit or killed**.
       - Hits use [ElasticSearch's update API with if conditions](https://www.elastic.co/guide/en/elasticsearch/reference/master/docs-update.html)
     - When a ship's health reaches zero ElasticSearch is the first to know;  
       Elastic sends a [WebHook POST request](https://www.elastic.co/guide/en/elasticsearch/reference/current/watcher-api-put-watch.html) to the compute node controlling the killer ship, telling it the other ship was successfully killed.


### NOTE: This design is no longer in use and is kept here for reflective purposes 
