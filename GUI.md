# GUI
Nothing too special we just used 7k's macros and lvgl templates to create a simple three page GUI to print values, reset sensors + motors and choose our auton.

## Auton Selector
At the top of the screen we have a line that prints what auton is currently selected as well as having a picture on the right to show the general path that it will take. For states we had 6 different autons (Left 1/2 AWP, Right 1/2 AWP, Full AWP, Two Goal, Middle Goal). Heres an old video of our [screen](https://youtu.be/CETrG6-x1uw).


## Debug Page
Shows current state of the chassis and also the imu heading. We also had a temp value spot to change quickly to any other value we needed to test when debugging.

## Reset Page
Just a page with a bunch of buttons for resetting motor encoders, testing pneumatics, or spinning the chassis. 