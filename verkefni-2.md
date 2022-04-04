verkefni2a:[yt link](https://youtu.be/YMc-E5UanH4)
verkefni2b:[yt link](https://youtu.be/221FTqY2FpU)

``` c

#include "vex.h"

using namespace vex;

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();  
  
  Drivetrain.driveFor(forward,1200,mm);
  Drivetrain.turnFor(left, 90, degrees);
  Drivetrain.driveFor(forward,1200,mm);
  Drivetrain.turnFor(right,90,degrees);
  Drivetrain.driveFor(forward,1200,mm);
  Drivetrain.turnFor(right,95,degrees);
  Drivetrain.driveFor(forward,1200,mm);
  ArmMotor.setPosition(0, degrees);
  // Move the Arm up and hold the position for 2 seconds
  ArmMotor.spinFor(reverse, 300, degrees);
  wait(2, seconds);
  // Lower the Arm and hold that position for 2 seconds
  ArmMotor.spinFor(forward, 300, degrees);
  wait(2, seconds);
  // Stop the motor. The arm will now lower all the way down due to gravity
  ArmMotor.stop();
  
  
  
}
```
