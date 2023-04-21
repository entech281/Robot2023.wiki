## Offseason ideas
* build a swerve drive
* use Beelink 5095 or similar with two cameras, accurately measure robot pose
* challenge: successfully move really fast between two targets, alining to a distance away from them
* review code from top teams. What tricks do they use? what libraries do they have that we can use? 

## Approach ideas
* write failing tests to guide students
* Have students present using github for effective learning and agility at a district qualifier 
* we have access to GA first field in Gwinett!  get access to to it so we can measure/inspect it
    * this year, tipping force and angles of the charge station would have been key
* novellis recycle aluminum-- 1000 lbs gets $2000 funding!

## equipment ideas
Carry on luggage with batteryz inverter, pit rig 
* Padded seat cushions also save spots on bleachers 
 * walton robotics: sds swerve, with falcons. built-in wpilib odometry/pose estimator
 * b-link mini-pc n5095 for vision https://www.amazon.com/Beelink-4-Cores-Processor-Computers-Ethernet/dp/B0B3DX3DGZ/ref=asc_df_B0B3DX3DGZ/?tag=hyprod-20&linkCode=df0&hvadid=598250021259&hvpos=&hvnetw=g&hvrand=6579675370762191880&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010831&hvtargid=pla-1687170165486&th=1
* Robot lifting straps, long to avoid bending with weight of robot
* Driver station should be good enough to have dev tools
* Battery powered usb switch for tehmthered firlds
## software ideas
1. RobotContainer -- combines robot state and robot context: has access to all subysstems
2. subsystem as command factory? or, command factories per subsystem? somehow devide up huge commandfactory or driveCommandFactory
3. base position control subsystem, base solendoid subsystem [ base classes to save shared functionality will work bettter ]
4. nice class to support easier shuffleboard layouts
5. new class: FieldCalculations or just Field? We have a lot of field dimensions spread across targetnode and AprilTagLocation maybe putting them in one place would be better
6. photon vision : what's needed to get a stable tag result?
7. add odometry for mechanum or tank drive
8. try using a space mouse and/or encoder wheel for drive control. space mouse would be uber cool for swerve!
9. base command should have a timeout, so we can easily provide maxiumum time for anything
10. MUST HAVE a well tuned gyro turn that's not intertwined with hold yaw
11. still have not found the right pattern for drive and filters and stuff. 
   * filters inside drive are good
   * methods enabling and disabling ones are hard to manage
   * maybe push and restore filter state object?
12. sync up tab stops and git newline settings. 
   * set up git to squash windows line endings
   * choose autoformatter for vscode, so that we can fix tabs, wrong imports, and also re-order public to private autoamtically
13. machker rules to prevent common coding errors
14. findbugs in the pipeline
15. how do you put a photonvision camera feed onto shuffleboard programmatically without starting another stream?
16. walton robotics uses two cameras with MULTITAG_PNP pose estimator
17. walton robotics uses SDS
18. command coding pattern/base command/unit test that prevents any mistakes of code that run code at construction vs initialize
19. dont run 10 step auto. start with step 5, then gradually add steps as they are proven. this shows 'relaible but constantly improving' to other teams vs 'says they do x but fail a lot'

## project/offseason ideas
1. Robot and team member trading cards for team members 
1. re-build the current code, but as minimal/cool as possible
2. build/test a swerve drive base
3. run the 2023 arm with smartmotion rather than simple position
4. learn how to use pathweaver (boltbot or swervebot) to do some moves. does it work on a romi?
5. build and test a simple 1 axis spark + limit switches linear axis for learning and testing position control code
6. custom shuffleboard widget for position control and solenoid base class, that allows live tuning in test mode. that would have saved 16 hours and counting this year. The sparkmax client is bad.



