Welcome to the Raspberri-Pi-GoPiGo-Robot-EKF-SLAM wiki!

[Project Pre-Propsal](https://www.dropbox.com/s/uav27ychzlihkk3/cs%206600%20project%20pre-proposal.pdf?dl=0)

[Project Presentation ](https://www.dropbox.com/s/l3jo6e1lqe6zzxn/CS%206600%20Project%20Presentation.pdf?dl=0)

**Project Milestones and status as of 11/28/15**

Purchase robot and assemble it – done 

Compute movement uncertainty - looking for accurate tool to measure distance and angles. Sears has a promising tool. - done. Got a digital protractor on 11/13/15

Issue robot movement commands and measure actual  movement - all commands tested 
and verified to work. Actual vs Expected measurements - done 11/15/15. 

Repeat multiple times and compute covariance matrix - done 11/15/15. 

Compute sensor uncertainty - done 11/28/15 

Measure distance to obstacles and compare with actual  distance - done 11/28/15 

Repeat multiple times and compute covariance matrix - done 11/28/15 

Install software to program on robot from laptop - done. Using VNC client. 

Choose python math library for doing matrix operations - done. Using Numpy. 

Choose algorithm for extracting landmarks - Done. Using Spikes. Evaluated RANSAC and decided not to implement it first time around. 

Code robot coastal navigation - done

Code EKF SLAM - not done





`import numpy

ROBOT_POSE_DIMENSIONS = 3
MOVEMENT_TYPE_FORWARD = 1
MOVEMENT_TYPE_ROTATE_IN_PLACE = 2
INITIAL_ROBOT_POSE = numpy.matrix([0, 0, 0]).T
INITIAL_ROBOT_LOCATION_UNCERTAINTY = numpy.matrix([[0, 0, 0], [0, 0, 0],[0, 0, 0]])

numberOfLandmarks = 0
currentRobotPose = INITIAL_ROBOT_POSE
currentRobotLocationUncertainty = INITIAL_ROBOT_LOCATION_UNCERTAINTY

MOVEMENT_UNCERTAINTY = numpy.matrix([[ 0.616954022989, -0.0256264367816, 2.15940804598],
                                     [-0.0256264367816, 0.185841954023, -0.707327011494],
                                     [ 2.15940804598,  -0.707327011494, 33.2555481609]])

def getDimensionTranslationMatrix():
    
    return numpy.matrix(numpy.pad(numpy.identity(ROBOT_POSE_DIMENSIONS), ((0, 0),(0,3*numberOfLandmarks)), 'constant', constant_values=(0)))

def getPredictedRobotPose(currentRobotPose, movementType, movementAmount):
    
    dimensionTranslationMatrix = getDimensionTranslationMatrix()
    
    newRobotPose = currentRobotPose
    if movementType == MOVEMENT_TYPE_FORWARD:
        newRobotPose += dimensionTranslationMatrix.T * numpy.matrix([0, movementAmount, 0]).T
    else:
        newRobotPose += dimensionTranslationMatrix.T * numpy.matrix([0, 0, movementAmount]).T
        
    return newRobotPose
    
def getMovementJacobian():
    
    return numpy.identity(3 * numberOfLandmarks + 3)
    
def getPredictedRobotUncertainty(currentRobotLocationUncertainty):
    
    movementJacobian = getMovementJacobian()
    dimensionTranslationMatrix = getDimensionTranslationMatrix()

    return movementJacobian*currentRobotLocationUncertainty*movementJacobian.T + dimensionTranslationMatrix.T * MOVEMENT_UNCERTAINTY * dimensionTranslationMatrix
    
print(getPredictedRobotPose(currentRobotPose = currentRobotPose,movementType = MOVEMENT_TYPE_FORWARD, movementAmount = 25))
print(getMovementJacobian())
currentRobotLocationUncertainty = getPredictedRobotUncertainty(currentRobotLocationUncertainty=currentRobotLocationUncertainty)
print(getPredictedRobotUncertainty(currentRobotLocationUncertainty=currentRobotLocationUncertainty))`