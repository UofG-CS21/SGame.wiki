
```c#
public bool HitCircle(Vector2 center, double radius, out Vector2? hitNear, out Vector2? hitFar)
```
This method computes the intersections with the given circle (either none, only `hitNear`, or both `hitNear` and `hitFar`). Returns false on no hit.

Mathematics explanation:

ray: P = rayOrigin + [cos(rayDir), sin(rayDir)] * t, t >= 0
circle: dot(Q, Q) = circleRadius^2, where Q = P - circleCenter
Then let P = Q and solve for t

You get a quadratic in the form c1 * t^2 + c2 * t + c3 = 0 where:

```c#
            double c1 = 1.0; 
            double c2 = 2.0 * Vector2.Dot(Q, DirVec);
            double c3 = Vector2.Dot(Q, Q) - radius * radius;
            double delta = c2 * c2 - 4.0 * c1 * c3;
```

We can the determine the intersection points. The number of intersections depends on the sign of delta.


```c#
public static bool CircleTriangleSideIntersection(Vector2 circleCenter, double radius, Vector2 linePoint1, Vector2 linePoint2)
```

This method determines whether on not a circle with the given center and radius will intersect a line representing one side of a triangle

```c#
            Vector2 lineVector = linePoint2 - linePoint1;
            Vector2 point1ToCircle = circleCenter - linePoint1;

            double lengthAlongTriangleSide = Vector2.Dot(point1ToCircle, lineVector);

            // If the length is negative, the cosine of the angle is negative, so it lies more than 90 degrees around linePoint 1
            // For that to intersect the triangle side, linePoint1 would already lie within the circle
            // But we have checked that in Case 1, so it must not lie. Therefore such circle does not intersect the triangle side
            if (lengthAlongTriangleSide > 0)
            {
                double sideLenghtSquared = lineVector.LengthSquared();

                // Since we want to keep using squared distances, instead of doing 
                // lengthAlongTriangleSide /= sideLength, we do
                // lengthAlongTriangleSide * lengthAlongTriangleSide / sideLengthSquared
                lengthAlongTriangleSide = lengthAlongTriangleSide * lengthAlongTriangleSide / sideLenghtSquared;

                // If the length along the triangle is greater than the side of the triangle
                // It would intersect with the line past the second triangle vertex
                // Which we have, as before, checked in Case 1
                if (lengthAlongTriangleSide < sideLenghtSquared)
                {
                    // We have the squared lengths of the vectors circle->point1 and point1->perpendicularPointOnLineVector
                    // We use Pythagorean theorem to find the length of side between circlePoint and perpendicularPointOnLineVector
                    // There is an intersection if it is not greater than the radius
                    // We never square-root either side of the Pythagorean equation
                    if (point1ToCircle.LengthSquared() - lengthAlongTriangleSide <= radius * radius)
                        return true;
                }
            }

            return false;
        }
```









```c#
public static bool CircleTriangleIntersection(Vector2 circleCenter, double radius, Vector2 A, Vector2 B, Vector2 C)
```

Returns true iff the circle centered at circleCenter with radius 'radius' intersects the triangle with vertices A,B,C  Based on this [article](http://www.phatcode.net/articles.php?id=459)

Mathematics Explanation with code:
```c#
// Case 1: Triangle vertex within circle

            // Calculate position vectors for A,B,C with origin at circleCenter (c stands for 'centered')
            Vector2 cA = A - circleCenter, cB = B - circleCenter, cC = C - circleCenter;

            // Check whether any of them are close enough to circleCenter
            if (radius * radius >= cA.LengthSquared()) return true;
            if (radius * radius >= cB.LengthSquared()) return true;
            if (radius * radius >= cC.LengthSquared()) return true;

            // Case 2: Circle center within triangle

            // We calculate the sign of the position of the circleCenter relative to each side
            // If it lies within the triangle, they will all be the same
            int sAB = pointLineSign(circleCenter, A, B);
            int sBC = pointLineSign(circleCenter, B, C);
            int sCA = pointLineSign(circleCenter, C, A);

            if (sAB >= 0 && sBC >= 0 && sCA >= 0) return true;
            if (sAB <= 0 && sBC <= 0 && sCA <= 0) return true;

            // Case 3: Circle intersects triangle side
            if (CircleTriangleSideIntersection(circleCenter, radius, A, B)) return true;
            if (CircleTriangleSideIntersection(circleCenter, radius, B, C)) return true;
            if (CircleTriangleSideIntersection(circleCenter, radius, C, A)) return true;

            // No intersections were found
            return false;
        }
```


```c#
 public static bool CircleSegmentIntersection(Vector2 circleCenter, double circleRadius, Vector2 segmentCenter, double segmentRadius, double segmentAngle, double segmentWidth)
```

Return true iff the circle cenered at circleCenter with radius circleRadius intersects the segment of a circle centered at segmentRadius, with its midpoint in the direction segmentAngle, and its angular width 2*segmentWidth

We have already checked for intersection between the triangle part of the circular sector and the ship circle. Therefore, we know there is no intersection between the edges of the circular sector and the ship. Thus, either the ship is strictly within the segment, Or all its points of intersection are within the segment itself.

In both cases, the center of the circle must be inbetween the angles formed by the circular sector's edges from its center. And if they are, and we know they are close enough to the circle to intersect, then they intersect.

So all we need to know is whether circleCenter lies between the angles of segmentAngle + segmentWidth and segmentAngle - segmentWidth

The difference between the angle formed by the circleCenter, and both the circular sector's angles, must be smaller than the difference between the circular sector's angles (i.e. the angle of circleCenter is closer to both edges of the circular sector, than they are to each other)

```c#
 public static void CircleTangents(Vector2 circleCenter, double circleRadius, Vector2 point, out Vector2 tg1, out Vector2 tg2, out double bisectAngle)
```

This method finds the two tangent points on a circle from an external point. `bisectAngle` will be set to the angle (0 to PI/2, in radians) between the line betwen `circleCenter` and `point` and one of the two tangents.

Consider the segment from `point` to `circleCenter` and the triangles it forms with the two radii from `circleCenter` to the tangents. Then if alpha is the angle between a radius and the line between the two centers, alpha = arccos(adj / hyp) = arccos(radius / centerDist). From that angle you can calculate the bisector angle at the external point, then the two tangent points as needed.


```c#
public static bool CircleCircleIntersection(Vector2 center1, double radius1, Vector2 center2, double radius2,
            out Vector2? inters1, out Vector2? inters2)
```

Calculates the intersection point[s] between two circles. Returns true if any intersection is found, setting `inters1` or both `inters1` and `inters2` appropriately. See: https://math.stackexchange.com/a/1367732

```c#
public static Vector2 Slerp(Vector2 a, Vector2 b, double t)
```
Performs spherical linear interpolation (slerp) between two vectors. See: https://keithmaggio.wordpress.com/2011/02/15/math-magician-lerp-slerp-and-nlerp/


```c#
public static double ShieldingAmount(Spaceship ship, Vector2 shotOrigin, double shotDir, double shotWidth, double shotRadius)
```

Returns the percentage (0.0 to 1.0) of damage covered by a ship's shield when it is being shot from `shotOrigin` with a cone of half-width `shotWidth` radians and length `shotRadius`.

```c#
double shipR = ship.Radius();
            if ((shotOrigin - ship.Pos).Length() <= shipR)
            {
                // No shielding if the shooter is shooting from INSIDE the other ship!
                return 0.0;
            }

            if (ship.ShieldWidth < 0.001)
            {
                // Fast-track
                return 0.0;
            }

            // IMPORTANT - ShotDir input is in degrees, and needs:
            // - Being clamped from 0..2pi (to prevent malicious input from breaking the code)
            // - Being normalized from -pi..pi (to prevent calculations below from potentially breaking)
            shotDir = MathUtils.NormalizeAngle(MathUtils.ClampAngle(shotDir));

            // Find the two tangent points from the origin of the shot to the ship + `tgAngle`, i.e.
            // the bisector angle between the (shot origin to ship center) line and the two tangents.
            Vector2 tgLeft, tgRight;
            double tgAngle;
            MathUtils.CircleTangents(ship.Pos, shipR, shotOrigin, out tgLeft, out tgRight, out tgAngle);

            // Bring the two angles formed by the shot tangents from
            // "center axis" space (= reference is the line between the center of the ship and the shot origin)
            // to "shot cone" space (= reference is the center axis of the shot cone)
            // Mark them "left" and "right", where left <= right always - but note that they can both be positive and/or negative!
            Vector2 shipCenterDelta = ship.Pos - shotOrigin;
            double shipCenterAngle = Math.Atan2(shipCenterDelta.Y, shipCenterDelta.X);
            double CAS2SS = MathUtils.NormalizeAngle(shipCenterAngle - shotDir); //< NOTE: Normalized, or things can break (deltas multiple of 2pi...)
            Console.WriteLine("shot dir: " + MathUtils.Rad2Deg(shotDir) + "°, CAS2SS: " + MathUtils.Rad2Deg(CAS2SS) + "°, tgangle: " + MathUtils.Rad2Deg(tgAngle) + "°");

            double tgLeftAngleSS = -tgAngle + CAS2SS, tgRightAngleSS = tgAngle + CAS2SS;
            Console.WriteLine("LA " + tgLeftAngleSS + " RA " + tgRightAngleSS);
            if (tgLeftAngleSS > tgRightAngleSS)
            {
                (tgLeftAngleSS, tgRightAngleSS) = (tgRightAngleSS, tgLeftAngleSS);
                (tgLeft, tgRight) = (tgRight, tgLeft);
            }

            // If the circle arc "cap" of the shoot cone intersects with the ship circle, take the intersection points
            // into account for raycasting calculations:
            // - Calculate the world-space angles from the shot origin to each point
            // - Bring the angles to "shot cone" space (= reference is the center axis of the shot cone)
            // - Mark them "left" and "right", where left <= right always - but note that they can both be positive and/or negative!
            Vector2? capHitLeft, capHitRight;
            double leftCapAngleSS = Double.NegativeInfinity, rightCapAngleSS = Double.PositiveInfinity;
            if (MathUtils.CircleCircleIntersection(shotOrigin, shotRadius, ship.Pos, shipR, out capHitLeft, out capHitRight))
            {
                Console.WriteLine("The circular part of the shot intersects the ship!");
                if (capHitRight == null) capHitRight = capHitLeft;

                // First put the intersection points so that the "left" cap hit point is nearest to the "left" tangent point,
                // and the "right" cap point is nearest to the "right" tangent point;

                double capDist1 = (capHitLeft.Value - tgLeft).Length(), capDist2 = (capHitRight.Value - tgLeft).Length();
                if (capDist2 < capDist1)
                {
                    (capHitLeft, capHitRight) = (capHitRight, capHitLeft);
                }

                // Now calculate angles between the cap hits and the shot origin and bring them from world-space to shot-space
                // **Only if the distance between the shot origin and the respective tangent point is greater than the distance
                //   between the shot origin and the respective cap hit point the cap hit point angles are using during
                //   raycast angle calculations!!** (draw a picture if this sentence is not clear)
                Vector2 leftCapDelta = capHitLeft.Value - shotOrigin, rightCapDelta = capHitRight.Value - shotOrigin;
                Vector2 leftTgDelta = tgLeft - shotOrigin, rightTgDelta = tgRight - shotOrigin;
                if (leftCapDelta.LengthSquared() < leftTgDelta.LengthSquared())
                {
                    leftCapAngleSS = Math.Atan2(leftCapDelta.Y, leftCapDelta.X) - shotDir;
                }
                if (rightCapDelta.LengthSquared() < rightTgDelta.LengthSquared())
                {
                    rightCapAngleSS = Math.Atan2(rightCapDelta.Y, rightCapDelta.X) - shotDir;
                }

                Console.WriteLine($"leftCapAngleSS={MathUtils.Rad2Deg(leftCapAngleSS)}°, rightCapAngleSS={MathUtils.Rad2Deg(rightCapAngleSS)}°");
            }
            // else just ignore the cone cap -> the values being set to +/-infinity will do the trick

            // Normalize angles so that they are in the -180° to 180° range
            // (This is to make sure the Min/Max comparisons below work)
            tgLeftAngleSS = MathUtils.NormalizeAngle(tgLeftAngleSS);
            tgRightAngleSS = MathUtils.NormalizeAngle(tgRightAngleSS);
            if (!Double.IsNegativeInfinity(leftCapAngleSS)) leftCapAngleSS = MathUtils.NormalizeAngle(leftCapAngleSS);
            if (!Double.IsPositiveInfinity(rightCapAngleSS)) rightCapAngleSS = MathUtils.NormalizeAngle(rightCapAngleSS);

            // Now need to raycast from the shot origin to the ship.
            // - Everything "behind" the tangent points is covered by the rest of the ship.
            // - On the left and right hand sides of the cones, one only checks for shielding up to:
            //   - The side of the shot cone; or
            //   - The tangent on that side; or
            //   - The intersection between the circle arc "cap" of the shoot cone and the circle of the ship
            // Note that "left" and "right" edges are specular in the direction they choose between the edge of the shot cone and the tangent on that side!
            double leftRayAngleSS = Math.Max(Math.Max(-shotWidth, tgLeftAngleSS), leftCapAngleSS);
            double rightRayAngleSS = Math.Min(Math.Min(tgRightAngleSS, shotWidth), rightCapAngleSS);

            Vector2? leftHitNear = null, leftHitFar = null;
            bool leftHit = new Ray(shotOrigin, shotDir + leftRayAngleSS).HitCircle(ship.Pos, shipR, out leftHitNear, out leftHitFar);
            Vector2? rightHitNear = null, rightHitFar = null;
            bool rightHit = new Ray(shotOrigin, shotDir + rightRayAngleSS).HitCircle(ship.Pos, shipR, out rightHitNear, out rightHitFar);

            if (!leftHit || !rightHit)
            {
                // Raycast missed - this should never happen here!
                throw new InvalidOperationException("Raycast missed during shield calculation!");
            }

            Console.WriteLine("LH = " + leftHitNear.Value + " RH = " + rightHitNear.Value);

            // Now calculate the bounding angles of the victim that is being shot at
            double leftVictimHit = Math.Atan2(leftHitNear.Value.Y - ship.Pos.Y, leftHitNear.Value.X - ship.Pos.X);
            double rightVictimHit = Math.Atan2(rightHitNear.Value.Y - ship.Pos.Y, rightHitNear.Value.X - ship.Pos.X);

            Console.WriteLine("From victim's point of view " + ship.Pos + ": " + leftVictimHit + "," + rightVictimHit);

            // Now calculate the intersection between the angles [leftVictimHit, rightVictimHit] and [victim.shieldDir - victim.shieldWidth, victim.shieldDir + victim.shieldWidth]

            return ShotShieldIntersection(leftVictimHit, rightVictimHit, ship);
```

```c#
public static double ShotShieldIntersection(double shotStart, double shotStop, Spaceship shielder)
```

Returns the fraction of the shot, specified by the bounding angles on the victim [shotStart, shotStop] that is shielded by the shielder's shield.

```c#
// we will work with positive angles 
            // (the amount of cases should be the same, but we don't have to think about negative values)

            shotStart = MathUtils.ClampAngle(shotStart);
            shotStop = MathUtils.ClampAngle(shotStop);
            // make it so that going from shotStart to shotStop is the arc of the shot, going counterclockwise

            Console.WriteLine("shot " + shotStart + "," + shotStop);

            // case 1: shot goes through the problematic point 0=2pi
            if (Math.Abs(shotStop - shotStart) > Math.PI)
            {
                // shotStart is thus the larger angle (below the x-axis), shotStop the other one
                double larger = Math.Max(shotStart, shotStop);
                double smaller = Math.Min(shotStart, shotStop);
                shotStart = larger;
                shotStop = smaller;
            }
            // case 2: it doesn't
            else
            {
                // The shot is the 'direct' path from smaller angle to higher angle
                // so shotStart is the smaller angle, shotStop is the larger one
                double larger = Math.Max(shotStart, shotStop);
                double smaller = Math.Min(shotStart, shotStop);
                shotStart = smaller;
                shotStop = larger;
            }

            double shieldStart = MathUtils.ClampAngle(shielder.ShieldDir - shielder.ShieldWidth);
            double shieldStop = MathUtils.ClampAngle(shielder.ShieldDir + shielder.ShieldWidth);

            // make it so that going from shieldStart to shieldStop is the arc of the shield, going counterclockwise

            // case 1: shield goes through the problematic point 0=2pi
            // iff both shieldStart and shieldStop are {smaller, larger} than shieldDir
            if (Math.Min(shieldStart, shieldStop) > MathUtils.ClampAngle(shielder.ShieldDir) || Math.Max(shieldStart, shieldStop) < MathUtils.ClampAngle(shielder.ShieldDir))
            {
                // shieldStart is the larger angle, shieldStop is smaller
                double larger = Math.Max(shieldStart, shieldStop);
                double smaller = Math.Min(shieldStart, shieldStop);
                shieldStop = smaller;
                shieldStart = larger;
            }
            // case 2: shield does not go through the problematic point 0=2pi
            else
            {
                // shieldStart is the smaller angle, shieldStop is larger
                double larger = Math.Max(shieldStart, shieldStop);
                double smaller = Math.Min(shieldStart, shieldStop);
                shieldStart = smaller;
                shieldStop = larger;
            }

            // now we want to sort the angles counter-clockwise, and have them in the order we would have encountered them
            // if we want for a counter-clockwise walk from shotStart
            // -> add 2PI to all angles smaller than shotStart
            if (shotStop < shotStart) shotStop += 2 * Math.PI;
            if (shieldStart < shotStart) shieldStart += 2 * Math.PI;
            if (shieldStop < shotStart) shieldStop += 2 * Math.PI;

            // If these values are identical, e.g. shieldStop == shotStop, it might be that you can fake-block/pass-through shields
            // this is an easter egg for hackers that want to fight double precision with their coordinated friend for no benefit 

            Console.WriteLine("Shooting from " + shotStart + " to " + shotStop + ", shielded from " + shieldStart + " to " + shieldStop);

            double[] angles = { shotStart, shotStop, shieldStart, shieldStop };
            Array.Sort(angles);

            double distanceShielded = 0;

            // case 1: shotStop is the first encountered angle after shotStart
            // either entire shot is in, or out, of the shield
            if (angles[1] == shotStop)
            {
                // if next angle is ShieldStop, we were in
                if (angles[2] == shieldStop)
                    distanceShielded = shotStop - shotStart;
                else    // otherwise we were out 
                    distanceShielded = 0;
            }
            // case 2: shieldStart is the first encountered angle
            else if (angles[1] == shieldStart)
            {
                // we will shield everything from this point to the next
                // (whether that is shieldStop or shotStop)
                distanceShielded = angles[2] - angles[1];
            }
            // case 3: shieldStop is the first encountered angle
            else
            {
                // we have been shielded the entire time from shotStart to here
                distanceShielded = angles[1] - angles[0];

                // if we encounter shieldStart before shotStop, we will be shielded for the final journey
                if (angles[2] == shieldStart)
                {
                    distanceShielded += angles[3] - angles[2];
                }
            }

            // return the proportion of the shot angle that we have been shielded for
            double distanceTotal = shotStop - shotStart;
            return distanceShielded / distanceTotal;
```

