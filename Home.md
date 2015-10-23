Welcome to the Raspberri-Pi-GoPiGo-Robot-EKF-SLAM wiki!

[Project Pre-Propsal](https://www.dropbox.com/s/uav27ychzlihkk3/cs%206600%20project%20pre-proposal.pdf?dl=0)

[Project Presentation ](https://www.dropbox.com/s/l3jo6e1lqe6zzxn/CS%206600%20Project%20Presentation.pdf?dl=0)

**Project Milestones and status as of 10/23/15**

Purchase robot and assemble it – done 

Compute movement uncertainty - looking for accurate tool to measure distance and angles. Sears has a promising tool. 

Issue robot movement commands and measure actual  movement - all commands except encoder movement tested 
and verified to work. Actual vs Expected measurements not done. 

Repeat multiple times and compute covariance matrix - not done 

Compute sensor uncertainty - not done 

Measure distance to obstacles and compare with actual  distance - not done

Repeat multiple times and compute covariance matrix - not done

Install software to program on robot from laptop - done. Using VNC client. 

Choose python math library for doing matrix operations - done. Using Numpy. 

Choose algorithm for associating observed landmarks to known ones - using Spikes. Evaluated RANSAC and decided not to implement it first time around. 

Code robot coastal navigation - not done

Code EKF SLAM - not done
