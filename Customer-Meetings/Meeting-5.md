# Meeting 5
### Date: 15/01/20

 ## Agenda

##### Time and location: 11:00 - 11:30; Library Level 3 Jura Lab

1. Testing workshop
2. Where we are as of now
3. Quadtree
4. GRPC



## Minutes

1. __Participants__
   * Matthew, Martin, Paolo, Samko, Adam, Mustafaa
2. __Due dates__
   
3. __Actions/Tasks__
    * Finish up the prototype

4. __Main points__  
   4.1. Testing workshop
    * Set up a workshop to go over testing techniques with Adam

   4.2. Where we are as of now
    * Finishing up the prototype
    * Paolo will work on shielding
    * Mustafaa and Martin will write up tests for scan using the new SUDO Api 

   4.3. Quadtree
    * Instead of using elastic search we have decided to go with the Quadtree idea proposed by Paolo 
    * Instead of having a cache layer, having a quadtree 
    * It is an indexing structure as an intermediate thing
    * Will be complex however a better solution to elastic
    * It does bring up the implication of having a robust communication system

   4.4. GRPC
     * Had a look at grpc, putting protocol buffers in the middle could be challenging, if we were to every single 
       command has a different structure 
     * unfortunately, there will be some delay 
     * Could possibly leave grpc till the end


   

5. __Most important points__
   * Continue working on the prototype
   
6. __Decisions__
   * Decided against elastic and are gonna go with the quadtree method instead



    

