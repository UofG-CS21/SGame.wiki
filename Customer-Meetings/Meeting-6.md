# Meeting 6
### Date: 29/01/20

 ## Agenda

##### Time and location: 11:00 - 11:30; Library Level 3 Jura Lab

1. What have we done
2. Collision detection
3. Persistence
4. Concurrency errors
5. Game loop



## Minutes

1. __Participants__
   * Matthew, Martin, Paolo, Samko, Adam, Mustafaa
2. __Due dates__
  
3. __Actions/Tasks__
    * Finish up merging into devel and tests

4. __Main points__  
   4.1. What have we done
    * Set up a stub for the arbiter
    * Looking at Enet
      * Enet has a one C header file
      * Problem: Enet asks for a maximum number of clients 
      * Solution: We agreed that we can make an assumption
    * and kafta for the event bus
    * Unit tests have been written
      * Maths has been double-checked
    * Fixed bug to handle an empty request

   4.2. Collision detection
    * Collision detection is hard to do, few ships per nodes is ok to work 
    * Adam is fine without collision detection but left it up to us
    
   4.3. Persistence
    * How do we actually store data?
      * Every couple of minutes we dump the node state in backing storage, if arbiter goes down we can accept that
    * Could be SQLlite or whatever (Our choice)
    * on the discussion storage of, We thought it would be a good idea for one big table instead of a separate table
 
   4.4. Concurrency 
     * Game loop -> updating could lead to errors 
       * what message is handled first
       * SQL database are about consistency which isn't important to us as we would have to re-index the table which may or may not be a bottleneck
    * Another suggestion was 2 times when we save 
      * Every 2 minutes, it doesn't update the database but it updates the nodes
      * Nodes only write to the database and will only read when loading it 

   4.5 Game Loop
    * We thought Adam wanted a main game loop
    * However a distributed one seems to be better in our case
   

5. __Most important points__
   * Continue working on the arbiter
   
6. __Decisions__
   * Decided on distributed game loop and data persistence
   * And to make an assumption on the maximum number of clients for Enet
    

