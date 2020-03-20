# February Customer Day
### Date: 26/02/20

 ## Agenda

##### Time and location: 13:30 - 14:00; Boyd Orr 720 Level 3 Lab

1. Presentation
2. Questions


## Minutes

1. __Participants__
   * Matthew, Paolo, Samko, Mustafaa
   * Adam

2. __Agenda__
   * Original goals - 1 minute
     * Write tests for shielding and combat  - 2 minutes
     * Implement Data Persistence - 2 minutes
     * Implement Horizontal Scalability via Quadtree - 5 minutes
   * Issues - 1 minutes
   * What we are working on for the final iteration - 5 minutes
   * Goals for next iteration - 2 minutes
   * Delivery - 4 minutes


3. __Actions/Tasks__
     * Everyone - Speaker
     * Samko - demonstrator
     * Paolo - Chair
     * Mustafaa - Keeping notes


4. __Main points__  


   4.1. Presentation

   * The presentation went according to the agenda, covered all topics within the time constraint
   * Went through our original goals:
     * Testing:
       * completed testing for shielding and combat
         * precision errors solved
     * Data persistence:
       * Planning on using centralised data storage
       * Considering SQLite 
       * Again Adam is fine with the notion that if the arbiter goes the down the game goes down
       * We explained that in order to complete other things within the project we lowered the priority and said we would get a basic form of data persistence 
     * Scalability 
       * Have refactored to include Async
       * Testing still passes where one node manages the universe
       * Still to implement the glue logic
   * Issues:
     * We discovered precision issues within our code which led to tests failing 
       * Solved this issue by migrating from float to double (This was time expensive when debugging for the tests failing) 
     *  Martin has excused absence, therefore we are working with a man down, however we are trying our best to manage with just us 4

   * Final iteration:
     * Discussed the final goals, mentioned that we would try to improve the quality of life of the codebase
      * Discussed that if we have time; we could implement good persistencey and bigger scale testing
   * Delivery:
     * Adam would like instructions on how to start up the project and is ok with the project being open source
     * He didn't specify but we will have a talk soon, at the moment we are thinking GitHub

 
   4.2. Questions  
   * Adam did not ask any questions in regards to the project, he agreed with the goals we set

5. __Most important points__
   * Implement horizontal scalability 
   * intensifying refactoring to ensure good quality code
   * Review handover closer to the time


6. __Goals for next iteration__
   * #78 Horizontal Scalability
   * #79 Refactoring
   * #80 Handover

