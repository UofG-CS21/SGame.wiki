#### Initial Meeting
>  Date - (22/10/19) <br />
>  Duration - 1 hour
* Adam introduced himself and got to know us. He made it clear that for the project to be a success we must effectively manage his expectations and ensure that we report how we overcame obstacles and challenges.
*  Aim of the project is load-test the tech stack and to see if it can scale horizontally ( add another server)
*  **Implementation:**
   *  Doesn’t necessarily have to be graphics, more focused on text-based 
   *  It does not have to be REST based however Adam did say it would be easier however it is our decision
   *  How fluid is the movement: Adam has left this up to us
   *  It can either be text-based or graphics
*  **Limits on the bounds:**
   *  None
   *  It is fine not to get a horizontally scaling server
*  **IP:**
   *  We can keep it open source or potentially sell it
*  **Teams:**
   *  Keep to two separate teams
   *  Adam is fine with the teams exchanging information and code 
   *  Adam is available for any help via email or in-person meeting
*  **How the game works:**
   *  The server gives little information, which is extremely vague, which you need to decipher it. (note: Server shouldn’t give out state it should responses to specific requests) 
   *  (Actions could potentially have a delay)
   *  If you want to track a spaceship, you will have to use energy (energy is related to the size of the ship). 
      * For example: 1 metre -> 1 joule of energy
   *  You scan for other ships.
   *  Scanning for another ship will require you to use a cone-like vision: the further away you scan the less information you get back (energy is required to scan; more energy will result in clearer vision).
   *  If the scan recovers that someone is there you may want to track the spaceship with the cone.
   *  If you kill a spaceship, you gain 50 per cent of their energy (almost like io games).
   *  You can kill a spaceship using weapons; however, the spaceship may have a shield (each use energy).
   *  shield and weapon have a relationship.
   *  For the weapons, you will select it a point and give it angle. A big angle will be heavily dispersed whereas a small one will be more accurate.
*  **Later stages:**
   * One the game has been developed, the final test can be locally or via aws.

**For the next meeting:**
* Read over the document Adam sent
* Build requirements
* Discuss options and possible implementations
