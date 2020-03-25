# Team Meeting 2

### Date: 25/10/19

## Agenda

##### Time and location: 13:00 - 14:00; Boyd Orr 720 Level 3 Lab

1. Technologies

## Minutes

1. **Participants**
   - Matthew, Paolo, Samko, Mustafaa
2. **Due dates**
   - Next meeting:
     - wireframes
     - user story
     - setting up ElasticSearch
3. **Actions/Tasks**
   - Mustafaa - Wireframes
   - Paolo - Setting up ElasticSearch
   - Matthew - User Stories
   - everyone(on discord) - Game Refinement
4. **Main points**  
   4.1. Technologies
   - For the API: we should use REST as the customer wanted that and after research, we couldn't find any reason not to use it
   - We must consider the server must run on Linux, whereas the client there is no platform requirements
   - Client-side we want to provide a skeleton client: so we would like easy to use language which the user could pick up, so either python or java
   - Looked into other alternatives such as MongoDB for the search, however, it doesn't have rust servers. Whereas as ElasticSearch is very well documented and is fast yet scalable
   - Framework/Language on the server side: .Net is only for windows, .Netcore is for all platforms however steeper learning curve and less documentation
   - While looking into c++ we noticed there was poor support for multithreading
   - The client wanted .Net to stress test however it does not support rust, leading to the question do we want to use .Netcore and rust, or solely rust, or .Netcore with C#

5) **Most important points**
   - Rust for serverside and python or java for clientside seems to be the most viable option
6) **Decisions**
   - The project will use a RESTful API
   - Rust for Serverside
   - Python or Java for Clientside

![](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/raw/docs/customerday/docs/MeetingDiagrams/Diagram1.jpg)
![](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/raw/docs/customerday/docs/MeetingDiagrams/Diagram2.jpg)
