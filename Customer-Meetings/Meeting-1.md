# Meeting 1 
### Date: 30/10/19

 ## Agenda

##### Time and location: 12:00 - 12:30; Library Level 3 Jura Lab

1. Technologies
2. Server
3. API prototype
4. Randomised Delay
5. Solution with .Net Core


## Minutes

1. __Participants__
   * Matthew, Martin, Paolo, Samko, Mustafaa, Adam
2. __Due dates__
   *
3. __Actions/Tasks__
   * n/a

4. __Main points__  
   4.1. Technologies
   * We discussed with Adam the viability of rust, Adam was concerned with the use of rust due to the steep learning curve 
   * Adam expressed the difficulty of using a technology such as rust
   * He empathised using a technology such as .Net (C#) as it will be easier to pick up as it is similar to java
   * Library to automate REST (Possibly)

   4.2. Server
   * There was an emphasis on blocking rather than multi-threading
   * Need to utilise the CPU as much as possible
   * For example:
     * a request then go to elastic search (this would all be a one thread situation in .Net Core)
   * Regards to our high-level diagram, we should start small (with one) then increment


   4.3 Prototype
    * It was explained that the prototype had to be the space game it could not be a substitute
    * Doesn't need to have everything - start basic
    * Maybe start building compute nodes 

   4.4 Randomised Delay
   * What happens if there is concurrent modification of game state -> Adam was unsure 
   
   4.5 Possible solution with .Net core
   * Get an open-source Apache and wrap it in a container 
   * have a .Net Core instance talking to Elastic

5. __Most important points__
   * Prototype has to be a space game
   * After outweighing the pros and cons rust has been replaced with .Net Core
6. __Decisions__
   * Changed technology from Rust to .Net core




