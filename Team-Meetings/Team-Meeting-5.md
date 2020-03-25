# Team Meeting 5

### Date: 04/11/19

## Agenda

##### Time and location: 13:00 - 14:00; Boyd Orr 720 Level 3 Lab

1. API Refinement

## Minutes

1. **Participants**

   - Matthew, Paolo, Samko, Mustafaa, Martin

2. **Due dates**

3. **Actions/Tasks**

   - Samko and Paolo - Documenting API

4. **Main points**  
    4.1. Refinements
   - Connection -> requires a token (the ships ID) -> which then establishes a connection<br/>
   - Disconnection -> requires token -> disconnects the player with the same token<br/>
   - Accelerate (optional time parameter -> how long the acceleration lasts -defaulted at infinite) -> takes in degrees ( 0 is world-coordinate x-axis, anticlockwise) and magnitude which is the magnitude of the acceleration
     or x and y where x and y is the magnitude of acceleration in the respective direction (Must have a token to indicate what to ship to scan from etc)<br/>
   - Scan -> scans an angle from the area pinpointed (Inputs direction and angle)<br/>
   - passive scan -> scans the ships radius and costs no energy<br/>
   - Update -> there will be different calls for different updates e.g. general update or enemy update(documented in the API document)<br/>
   - Fire will require the direction, angle and energy

5) **Most important points**
   - Every call requires a token
6) **Decisions**
   -
