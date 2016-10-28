# Welcome to the LIDAR wiki!

Mentor: Mr. Easton  
Student Lead: Josephine Koe  
Team leads: Heather and Rithvik  

This wiki exists to promote "cooperitition".  If you don't know what this is then ask a veteran or mentor to explain it to you.  This is a **very important concept** for the team and FIRST Robotics Competition.

## Meetings
Team leads will hold meetings for their teams on their own schedule.  
Mr. Easton will hold a meeting every Monday evening 6pm - 9pm to cover topics related to this project  
Monday 9/19 - LIDAR kick-off meeting  
Monday 9/26 - Robot design (mechanical)  
Monday 10/3 - Electrical and RoboRIO  
Monday 10/10 - Arduino (the brains)  

## LIDAR
We’ll be using the LIDAR from Neato Robotics vacuum cleaners.  
Here are some YouTube videos (search for “XV-11 LIDAR” or “Neato”):  
<https://www.youtube.com/watch?v=zc0YykEFcR8>  
<https://www.youtube.com/watch?v=3AgFf34VoKc>  
<https://www.youtube.com/watch?v=ZkTrlSYaefg>  
<https://www.youtube.com/watch?v=jQXmtvD0Vsc>  

A lot of people have hacked the Neato LIDAR.  Google is your friend if you want to find any information.  

This is a good source for documentation on the communication to the LIDAR unit:  
<https://xv11hacking.wikispaces.com/LIDAR+Sensor>  
<https://xv11hacking.wikispaces.com/Interfacing+LIDAR+sensor+to+other+Devices>  

## Meeting powerpoints
9/19: <https://drive.google.com/open?id=0B2Rpb6jXfAbOeFhXeHFsakFsRkU>

## Robot design (mechanical)
Teams are free to design their own robots, but there are some guidelines to adhere to:  
1. The flashlight on both robots must be at the same height.  This way we only need one "goal"  
2. The LIDAR and Arduino will be mounted on a piece of plywood.  The plywood must be removable so that it can be exchanged or taken home if necessary.  The mounts must be the same for both robots.  
3. The LIDAR must be mounted lower than 4' off the ground.  This is the height of the goal wall  
4. Think about the height between the LIDAR and the flashlight.  If they are mounted at the same height, the LIDAR may "see" the goal in the wall.  This may be a good or bad thing - you decide!


## Electrical and RoboRIO
Electrical and RoboRIO must be competition-legal.  This means that the RoboRIO must control all aspects of the robot, including controlling the motors.  The Arduino will merely "suggest" the action the RoboRIO should take, but the RoboRIO is responsible for taking that action (like driving, turning or firing).  
  
The interface between the RoboRIO and the Arduino will be done using the digital I/O pins (DIO) on the RoboRIO.  One end of a 8-pin cable will be connected to the MVRT RoboRIO breakout board (http://www.ebay.com/itm/302022931157) and the other to the Arduino board.

## Interface between roboRIO and Arduino
There is an 8-pin cable between the RoboRIO and the Arduino. 
(There's a mistake in the image.  RoboRIO pins 1-6 should be 0-5) 
![](https://raw.githubusercontent.com/wiki/mvrt-115/LIDAR/images/lidar_pins.png)
![](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/904883bdb4770ff9c5ae4f4ddd559f4f.png)
 
## Figuring out where to go and how to get there
Once told by the human player that the robot is close to the correct shooting position, how do we determine where
the robot is and how to move it to the correct position?

(Add theories, methods and calculations here)

## Arduino
We'll be using the Arduino Pro Micro (similar to the Arduino Leonardo) as the brains of this project.  It will interface with the LIDAR to collect distance information, and will interface with the RoboRIO to instruct the robot how to drive. 

You can download the Arduino IDE (integrated development environment) [here](https://www.arduino.cc/en/Main/Software).  The software runs on Windows, Mac and Linux.  After installing the IDE you should download the latest Arduino LIDAR sketches (programs) from [here](https://github.com/mvrt-115/LIDAR).

You need to select the correct target board.  Go to Tools -> Board and select "Arduino Leonardo".  The Arduino Pro Micro uses the same microcontroller as the Leonardo so this is the right board to use.   
  
### Arduino Sketches
1. RobotMove - Simple sketch that shows how to get the robot to move  
2. LidarTest - Very complete sketch that gets readings from the LIDAR and processes them 
3. PuppyDog - Extension of LidarTest sketch that has the robot following its owner



(Arduino-specific concepts here)