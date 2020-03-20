# Meeting 3
### Date: 20/11/19

 ## Agenda

##### Time and location: 12:00 - 12:30; Library Level 3 Jura Lab

1. Interface
2. Possible delay in shielding feature
3. Authentication
4. Disconnection
5. Web API example
6. HTTP2
7. Initial findings in the research of caching systems
8. Garbage Collection

## Minutes

1. __Participants__
   * Matthew, Martin, Paolo, Samko, Adam, Mustafaa
2. __Due dates__
   
3. __Actions/Tasks__
    * N/A

4. __Main points__  
   4.1. Interface
    * We would like to make an interface in the middle that uses async 
    * so we can simulate elastic search
 

   4.2. Delay in features
    * Described to Adam that we may not be able to complete the shielding feature due to deadlines and exams

   4.3. Authentication
    * In the future to avoid players from farming kills by making multiple ships, we should introduce some sort of authentication, i.e login with Facebook and perhaps have a random delay between an hour and a day.

   4.4. Disconnection
     * When a player disconnects (Manually) we were thinking of doing it manually and giving them a timer (e.g 10 seconds to disconnect) or another method would be if they were in a fight the last player would get the disconnected players point.

   4.5. Web API example
    * We looked into the example API on the Microsoft website, and after consideration, we ended up keeping HTTP server but we copied ASP.Net rooting. We decided on this due to the complexity of the example and the fact that we did not need much of what it has.

   4.6 HTTP2
    * We looked into using HTTP2 however that would result in us using protocol buffers for every connection, which means that would need to add support for HTTP2 and GRPC, therefore, adds extra complexity. 

   4.7 Caching Systems
    * Possible initial idea of using a hashmap cache, not using something distributed 
      * Problem is that how does one node know what the other is doing 
  
   4.8 Garbage collection
    * We were considering a node that collects ships that are idle for too long etc
      * This isn't a major issue and therefore we will come back to it later

5. __Most important points__
   * Setup the runner with a shell background
     * Will most likely look into using a container
   * Use docker to test elastic search
   * Set up unit testing
   * Shielding might be delayed due to constraints (exams)
   * Automated rooting is working 



6. __Decisions__
   * Work on issues in the backlog
   * We won't be using the web API example as a template
   * We will not be using HTTP2


    

