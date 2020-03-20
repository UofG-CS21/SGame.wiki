# Meeting 2
### Date: 06/11/19

 ## Agenda

##### Time and location: 12:00 - 12:30; Library Level 3 Jura Lab

1. Scanning/Shooting
2. Energy

## Minutes

1. __Participants__
   * Matthew, Martin, Paolo, Samko, Adam, Mustafaa
2. __Due dates__
  
3. __Actions/Tasks__
    * Jobs
      * Automated testing – Paolo & Matthew
      * Research framework for REST API – Samko & Mustafaa
      * Client – Martin
      * Code reviewer - Anyone

4. __Main points__  
   4.1. Scanning/Shooting
    * Better client programmers are supposed to get an advantage (not because of random number generator but because of the way they code the client)
    * Delays only to handle server load but not part of the game
    * We could scan and take back a list of what you see – server knows but we could transform so that it’s vague
    * We could combat the delays with a slow tic rate or a smaller random delay (we can choose)
    * We could have a vagueness in scan – if ship in your radius but not given enough energy, don’t tell user where it is
   
   4.2. Energy
    * Rates based on radius changed to rates based on area for game balance
    * May be difficult as growing quadratically but it is up to us

5. __Most important points__
   * Updated customer on CI, refinements and made him aware that we’re using DotNet Core 3.0
   * Updated him about changes to game design as Elastic doesn’t recognise the radius of the circle
     * Going to approximate with octagons, scan using cone triangle and compute the radius of nodes
   * Customer said we can change requirements, database or distributed cache
   * Customer believes it will be difficult to do horizontal scaling
     * Need game state to keep updated
     * Both servers need to know there is movement
       * We could maybe update database – 1 server per compute 
   * Game loop per area of space which gets players who have not been updated in last second from Elastic – Issues as writing to elastic isn’t quick as indexing so if too many, it may be outdated as it takes time so we could use update points via elastic or an overflow server using a queue system



6. __Decisions__
   * Next Steps 
     * We should have a working prototype of the client that connects, disconnects and runs through the CI tests (use Black-box testing using a python script)
     * We should also have a professional presentation showing what we have achieved so far, design decisions/disagreements with the customer as well as our overall plan for the next sprint and iteration
     * We should also have a clear testing strategy 


