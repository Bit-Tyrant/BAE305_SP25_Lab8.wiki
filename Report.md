# Lab 8 -- There's an App for That: App Development
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***

&nbsp; The goal for this lab was to create an app for a mobile device to control the robot car we've been building. Using provided libraries in the lab document, previous code, and the app developer program, we were able to produce an app that was capable of interfacing with the robot car. We constructed the application and were able to deliver commands from the desktop application to the robot car. We could succesfully control our car in four directions and varying speeds.  We did not however reach the goal of Part 2 where we could get the robot to move using bluetooth and the mobile app. Dr. Jarro was kind enough to demonstrate what the final product was as the final issue was a matter of getting our phones to connect to the correct bluetooth module, and debugging our bluetooth code, which we were still having problems with when we ran out of time. 

***
## Materials
***

•	SparkFun Inventor’s kit

&nbsp; o	RedBoard

&nbsp; o	Ultrasonic sensor

&nbsp; o	Two motors

&nbsp; o	Motor Driver

&nbsp; o	Battery pack

•	A cable/adaptor to connect the smartphone to the RedBoard

•	An HC-05 Bluetooth UART Module



***
## Assembly Procedures
***

&nbsp; The physical device, that is, the robot car and its wiring, had been constructed to the specifications in Lab 6. We attached the wheels to our breadboard so it could drive around as a car and for the second part we attached a blue-tooth device to use the app wirelessly. The most complicated assembly was online at MIT App Inventor, where we used block code to construct our functions for the app. Below are photos of our interfaces on the website. We decided to use a text box instead of buttons which made the design simpler, as we did not have button functions in our block code, only a function for sending our text entry to the serial port on our arduino program. This ultimately made our ending app less user friendly, but helped woth assembling the app. The full block code for our first app is included below in figure 2. The blocks we added for connecting to the bluetooth module are figure 3.  

![Screenshot 2025-04-02 214054](https://github.com/user-attachments/assets/9d0d09b9-870a-4b38-8f5c-80299e3ac875)
* Figure 1: Our USB app interface on the left and our Bluetooth App interface on the right

![Screenshot 2025-04-02 220402](https://github.com/user-attachments/assets/b30c546f-97d7-4135-911e-e25a6b0b97f1)
*Figure 2: Our block code for the first app.*

![Screenshot 2025-04-02 215455](https://github.com/user-attachments/assets/3084d647-2d86-4a74-9b14-9cc718171efa)
* Figure 3: A section of our modified block code to use the list picker to connect to the Bluetooth receiver for Part 2*

***
## Test Equipment
***

•	A Computer running Arduino IDE, and Chrome Browser.

•	A smartphone running an Android OS with the MIT AI2 Companion app installed.
***
## Test Procedure and Results
***
### Part 1: USB Serial Control
1. Uploaded Arduino code from Lab 6 to RedBoard
2. Downloaded app from website as Android app
3. Connected Android phone via USB-C cable
4. Sent test commands through app to run the car 4 directions
   - `f 70`
   - `b 70`
   - `r 70` 
   - `l 70` 
*RESULTS* : Successfully used the app to control the car the same as we did with the serial port in Lab 6. It wasn't totally user-friendly as we had to paste our command into the text box, but it worked.

### Part 2: Bluetooth Control
1. Wired a blue-tooth receiver onto the pin output for the redboard
2. Modified app to use BluetoothClient( Figure 3 )
3. Attempted to modify our arduino code from Lab 6 to contain new syntax from Dr. Jarro to control the car wirelessly but ran out of time( Figure 4)
*RESULTS*: We were not able to finish debugging our code. Our app and bluetooth receiver were set up, but we could not get the code to work for Part 2 in the alotted time.

```cpp

const byte numChars = 6;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[1];         // char type variable for the direction of the robot
//                         botDirection[0] = 'f' (forward), 'b' (backwards)
//                         'r' (right), 'l' (left), 's' (stop)
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
const int RED = 5;
const int GREEN = 4;


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

/********************************************************************************/
void setup()
{
  Serial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(RED,OUTPUT);
  pinMode(GREEN,OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  //Serial.print("Distance: ");
  //Serial.println(distance);
    delayMicroseconds(50);

  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.println(botDirection);
  }

  recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDir[0]);
    Serial.println(motorSpeed);
   
  }

  if (distance > 10)
  {                                                     //if the switch is in the ON position
    if ((botDir[0] == 'f') || (botDirection == "f"))                         //if the entered direction is forward
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
      digitalWrite(GREEN,HIGH);
      digitalWrite(RED,LOW);
    }
    else if ((botDir[0] == 'b') || (botDirection == "b"))                    //if the entered direction is backward
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
      digitalWrite(GREEN,HIGH);
      digitalWrite(RED,LOW);
    }
    else if ((botDir[0] == 'r') || (botDirection == "r"))                     //if the entered direction is right
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
      digitalWrite(GREEN,HIGH);
      digitalWrite(RED,LOW);
    }
    else if ((botDir[0] == 'l') || (botDirection == "l"))                   //if the entered direction is left
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
      digitalWrite(GREEN,HIGH);
      digitalWrite(RED,LOW);
    }
    else if ((botDir[0] == 's') || (botDirection == "s"))
    {
      rightMotor(0);
      leftMotor(0);
      digitalWrite(GREEN,LOW);
      digitalWrite(RED,HIGH);
    }
  }
  else if (distance < 10)
  {
    if ((botDir[0] == 'b') || (botDirection == "b"))
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (Serial.available() > 0 && newData == false)
    {
      rc = Serial.read();

      if (rc != endMarker)
      {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars)
        {
          ndx = numChars - 1;
        }
      }
      else
      {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index

    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    botSpeed = atoi(strtokIndx);     // convert this part to an integer
}
```
*Figure 4: Our attempt at rewriting the code for Lab 6*



***
## Discussion
***

In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?

&nbsp; In Lab 6, the minimum speed was 23. In Lab 8, with the car fully assembled, we tested the minimum speed to be closer to 70.

***
## Conclusion
***

&nbsp; This lab helped us see the development process of a simple app firsthand and see it operate an RC car which was very satisfying. While we weren't able to get our car to move with Bluetooth, we got to see the complications that added to the interface and the code and see the final thing work in Dr. Jarro's demonstration. Overall, this was a good experience to see the process in broad strokes for a single lab. We also got to see how all the different layers of app development work together, integrating hardware with software on the RedBoard and writing the block code for the app to interact with that program. 