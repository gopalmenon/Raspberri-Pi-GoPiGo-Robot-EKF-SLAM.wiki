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

try:
    x_y_theta_errors = [[2.6,0.35,1,0.25,1,1.9,0,0.1,0.5,1,0.85,0.7,0.25,1.3,2.1,0,0,-0.2,0.2,0,0.1,0,-0.05,-0.15,0.3,0.3,0.7,-0.5,-0.9,-0.7],
                        [0.14,-0.61,-0.11,0.14,-0.21,-0.56,-0.36,-0.56,-0.61,-0.26,-0.61,-0.61,-0.36,-0.76,-0.16,0,0,0.2,0.1,0.2,0.4,0.4,0.1,-0.35,0.2,0.6,0.8,0.4,-0.6,-0.8],
                        [6.45,0.90,2.52,0.62,2.53,4.87,0.00,0.26,1.29,2.53,2.19,1.80,0.64,3.37,5.29,-5.00,-10.00,-1.70,-3.05,-8.50,-4.75,2.55,-2.60,-4.80,-10.55,-8.05,12.80,-9.20,-4.40,11.00]]
                    
    print("Movement covariance matrix is ", numpy.ma.cov(x_y_theta_errors))

    range_theta_signature_errors = [[7.1225,16.12,14.43,25.94125,21.08625,31.02,6.86875,15.08875,20.0225,14.485,26.37,24.18,12.66,21.08625,12.3275],
                                    [-13.05,-10.04825796,-1.65,-13.1,-14.95,-8.15,-7.65,-6.3,-19.85,-12.55,-9.05,-12.75,-16.05,-19.90391128,-8.5],
                                    [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]]
                    
    print("Sense covariance matrix is ", numpy.ma.cov(range_theta_signature_errors))

except numpy.linalg.linalg.LinAlgError as err:
    print("Matrix operation error")
    print(err.message)`