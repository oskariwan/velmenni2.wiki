[youtube hlekkur](https://www.youtube.com/shorts/qWlLaPnzPRY?&ab_channel=Respect999%2B)

``` c
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       C:\Users\oskar                                            */
/*    Created:      Mon Apr 04 2022                                           */
/*    Description:  V5 project                                                */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// Vision5              vision        5               
// Drivetrain           drivetrain    10, 1, H        
// ArmMotor             motor         8               
// ---- END VEXCODE CONFIGURED DEVICES ----


#include "vex.h"

using namespace vex;

event checkRed = event();
event checkBlue = event();
event checkGreen = event();
bool found = false;
void hasRedCallback() {
  Brain.Screen.setFont(mono40);
  Brain.Screen.clearLine(3, black);
  Brain.Screen.setCursor(Brain.Screen.row(), 1);
  Brain.Screen.setCursor(3, 1);
  Vision5.takeSnapshot(Vision5__BLUE1);
  if (Vision5.objectCount > 0) {
    Drivetrain.setDriveVelocity(20,percent);
    int width = Vision5.objects[0].width;
    Brain.Screen.print("Breidd:");
    Brain.Screen.print(width);
    if(width < 100){
      if(Vision5.objects[0].centerX < 154 && Vision5.objects[0].centerX > 156){
        Drivetrain.drive(forward);
      }
      
      else if(Vision5.objects[0].centerX < 140){
        Drivetrain.setDriveVelocity(5,percent);
        Drivetrain.turn(right);
      }
      else if(Vision5.objects[0].centerX > 165){
        Drivetrain.setDriveVelocity(5,percent);
        Drivetrain.turn(left);
      }
    
    }else{
      Drivetrain.stop();
    }
  } else {
    Brain.Screen.print("Blár teningur ekki fundin");
    Drivetrain.stop();
  }
}



int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();

  checkRed(hasRedCallback);
  
  while (true) {
    checkRed.broadcastAndWait();
    };
    wait(1, seconds);
  }


```