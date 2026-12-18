# 4-Diff
A 4 pod differential swerve drive base, because why not?

## The Plan
### 1. Design a functioning cyclodial gearbox
* The motor input speed is too high, the torque is too low, and I don't want to machine any more gears than necessary.  
* Hopefully it won't melt or rattle itself apart. I will not be very happy if it does.  
* I should probably learn to how preform stress analysis.  

### 2. Design a differential swerve pod
* Probably should explain what a differential swerve (hence forth, referred to as a "diffy") is.  
* Essentially there are 2 motors work together to drive one wheel.  
* Run the two motors at the same speed, and you will go in a straight line (Hopefully forwards).  
* Interesting stuff occurs when one motor is running at a different speed. The wheel is supposed to turn in a controlled and intentional manner. (See #4)  
* In theory the wheel should be able to turn in both the axial and radial directions infinitely.  

### 3. Create a frame and strap 4 diffy pods and 8 cyclodial gearboxes with motors to it
* Add compliant bumpers (See #4 for why)  
* This seems simple enough.  
* Nevermind **electronics and sensors** exist.  
* Avoid creating a fire hazard.  
* Don't burn out parts.  
* Actually add sensors this time (I did not think about electronics at all on my last project).  

### 4. Figure out how to code a diffy
* Apparently it is difficult for an experienced coder to make a diff work properly and go in the intended direction.  
* I am an inexperienced coder, I haven't touched a line of code in 5 years. I can barely use Github.  
* If I add bumpers and reduce the motor power until I have it coded properly, I can minimize the number of holes that will be added to the wall.  

### Maybe replace the 3D printed drive parts with CNC'd ones
* CAMing bevel gears sounds (not) fun.  
