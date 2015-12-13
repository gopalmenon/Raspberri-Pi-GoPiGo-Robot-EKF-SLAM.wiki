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

numpy.pad(matrixArray, ((0, 0),(0,columnsToAdd)), 'constant', constant_values=(whatToAdd))