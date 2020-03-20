# January Customer Day
### Date: 22/01/20

 ## Agenda

##### Time and location: 14:00 - 14:30; Boyd Orr 720 Level 3 Lab

1. Presentation
2. Questions


## Minutes

1. __Participants__
   * Matthew, Paolo, Samko, Mustafaa, Martin
   * Adam

2. __Agenda__
   * Original goals - 1 minute
   * Rest protocol alternatives - 2 minutes
   * Define Rest API - 2 minutes
   * Horizontal Scaling - 2 minutes
   * prototype - 5 minutes
   * Issues - 2 minutes
   * Goals - 2 minutes
   * Details - quadtree + Horizontal scaling - 10 miniutes
   * Questions - 4 minutes


3. __Actions/Tasks__
     * Everyone - Speaker
     * Samko - demonstrator
     * Paolo - Chair
     * Mustafaa - Keeping notes
     * Martin - Timekeeping


4. __Main points__  


   4.1. Presentation

   * The presentation went according to the agenda, covered all topics within the time constraint
   * Discussed and justified any changes we made to the game, API etc


   * **Demonstration**
     * Showing combat client
     * Showing the game balance i.e you can scan quite a lot and shoot can be powerful
   * Adam mentions the return data from the API
     * Which we explained we only had for debugging


   * Adam mentioned that the ship size could be reduced as you get hit. The size declares the capacity of the energy you store => if I use all my energy to destroy a ship what’s my benefit?
     * He preferred our way of handling such a situation
 
    * **Issues in the previous iteration:**
     * We need to have some sort of test coverage
     * We explained to Adam the situation that we have both white and black box testing and it can be difficult to test in certain circumstances since we don’t return anything


   * **Quadtree**
     * Current system locally stores ships in the hash map, will break when things get into a bigger scale
     * The quadtree takes a universe of a fixed size and divides it in quads (Look class discussion for more details)
     * On the idea of the quadtree Adam did not like that it would connect
 directly to a node and instead suggested it connect to a load balancer
     * As we grow give the client all the load balancer end points then the nodes need to inform the arbiter

     * The arbiter can shut down empty ships
     * Running a server per area per spaceships
     * Using some sort of garbage collector    

     * **Data persistency: Once every 3-4 minutes store the positions**
     * Possibly look into Apache kafka
       * Can scale indefinitely 
     * The clients can say to arbiter I’m listening to the message 


   4.2. Questions  
   **Diagram concerns Q&A**
   * Can we upgrade, restart, What if we lose power?
   * Answer: If the server loses power the sessions ends 

   * What if the arbitrator goes down?
   * Answer: the whole system goes down
   
   * What if scan enters another area?
   * You do a tree walk to the area 
   * Multicast event bus
   * Enet on top of UDP for messaging bus 

5. __Most important points__
   * Think of Game loop for future
   * Consider database for data persistence
   * Refinement of the quadtree
   * Testing


6. __Goals for next iteration__
   * #61 Write tests for shielding and combat
   * #63 Implement Data Persistence
   * #64 Implement Horizontal Scalability via Quadtree


