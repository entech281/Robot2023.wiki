## Audacious Goal: 3 piece auto! ( 2 cones, 1 cube high in a link )

## Approach
 * Step 1: Prototyping/measuring,   (2-3 practices 3/27- 3/30 )
 * Step 2: select strategy and identify components ( 1 practice)
 * Step 3: develop and test individual components  ( weekend of 4/1 - 4/2 )
 * Step 4: integrate and test ( 4-3 - 4/4 )

## Alignment and Navigating ideas
  * Vision -based alignment
  * Use current on elbow  combined with angle to detect successful deployment
  * use arm and middle-post for positive side-to-side alignment
  * Can photon vision guided pickup of a colored object

## Prototyping/Testing ( 2 or 3  practices-- 8 hr )
Our auto routine will consist of several components, including moves, picking up parts, etc.  
Before we start coding, we want to understand the repeatability and timing of the individual pieces. 

If we skip this step, we will risk investing a lot of time in a routine that can't be made reliable enough.

We want to test these quickly. Many of the tests below can be completed using teleop and careful driving, or with commands we already have.

 1. Test photovision colored object pipelines
      * Can we get them to work?
      * How accurate?

1. Basic timing testing
      * How long (seconds) does it take to move from start to  the game pieces on the field ( seconds ).   
      * if it takes 3 seconds to deploy a cone, how much time do we need for 3 pieces?

 1. test repeatability and speed of encoder-based drive forward drive from a known position
      * i will bring big chart paper so we can measure repeatability
      * what is the accuracy range?
      * how much effect does driving over the cable channel have? ( i'll bring something with similar dims)
      * characterize repeatability vs speed

 1. test repeatability of sideways driving to a target straight to a location
      * with/without vision
      * chart paper to measure repeatability
      * characterize repeatability vs speed

 1. test repeatability of position after gryro turns
      * when we do two in a row, to position X and then back to original, how much has our position changed?
      * what is the repeatability of the gripper after a single turn ?

 1. test picking a cone and a cube up from the floor
      * how repeatable is it?
      * what deceleration and approach speed is needed to be successful?

 1. test using the arm and middle scoring location to align to upper scoring location
      * does it work? 
      * how fast can we go and still have it safe for the robot?
 
 1. test measuring current on arm
      * can we detect when the cone hits the post?

 1. can we read the apriltag long enough and accurately enough to grab a game piece?
      * how long till we lose vision of the tag?
      * can we get more accuracy if we accept a lower framerate? ( more pixels )

## Decide strategy -- cone or cube first?

## Start coding!
 1. Tune speed of current deploy
     * currently takes 5 seconds, and is 1005 reliable. how fast can we get it without losing reliability?
