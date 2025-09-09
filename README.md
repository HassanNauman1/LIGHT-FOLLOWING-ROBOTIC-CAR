# LIGHT-FOLLOWING-ROBOTIC-CAR
The Light Following Robotic Car is a sensor-based robotic system designed  to detect and follow a light source. It utilizes LDR (Light Dependent  Resistor) sensors to determine the direction of the brightest light and  navigates toward it using DC motors. The robot is programmed through  Arduino using C++ logic and the Adafruit Motor Shield library


#include <AFMotor.h>  // **Library** to control motors using Adafruit Motor Shield 
// **#define** preprocessor directives to assign analog pins to LDRs 
#define LDR_LEFT A0 
#define LDR_CENTER A1 
#define LDR_RIGHT A2 
// **Object creation** using the AF_DCMotor class 
AF_DCMotor motorLeft(1);   // Connected to M1 
AF_DCMotor motorRight(3);  // Connected to M3 
// **Global variables** to store sensor values and threshold 
int sLeft, sCenter, sRight; 
int lightThreshold = 300;  // Can be adjusted based on room lighting 
void setup() { 
Serial.begin(9600);  // **Function** to begin serial communication at 9600 baud 
} 
void loop() { 
// **Function calls** to read analog values from LDRs 
sLeft = analogRead(LDR_LEFT); 
sCenter = analogRead(LDR_CENTER); 
sRight = analogRead(LDR_RIGHT); 
// **Serial printing** to monitor sensor values 
Serial.print("Left: "); Serial.print(sLeft); 
Serial.print(" | Center: "); Serial.print(sCenter); 
Serial.print(" | Right: "); Serial.println(sRight); 
// **if-else structure** to decide robot's movement 
if (sLeft > lightThreshold && sCenter > lightThreshold && sRight > lightThreshold) { 
// All sensors detect normal room light — STOP 
Serial.println("Room light only — Stopping"); 
motorLeft.setSpeed(0);
 motorRight.setSpeed(0); 
motorLeft.run(RELEASE);
        //
 motorRight.run(RELEASE); 
} 
 **Method** to set motor speed 
       //
 **Method** to stop the motor 
else if (sLeft < sCenter && sLeft < sRight) { 
// Brightest light on the left — Turn Left 
Serial.println("Turning Left"); 
motorLeft.setSpeed(0); 
motorRight.setSpeed(180); 
motorLeft.run(RELEASE); 
motorRight.run(FORWARD);     // **Method** to run motor forward 
} 
else if (sRight < sCenter && sRight < sLeft) { 
// Brightest light on the right — Turn Right 
Serial.println("Turning Right"); 
motorLeft.setSpeed(180); 
motorRight.setSpeed(0); 
motorLeft.run(FORWARD); 
motorRight.run(RELEASE); 
} 
else { 
// Otherwise, move straight ahead — Forward 
Serial.println("Moving Forward"); 
motorLeft.setSpeed(180); 
motorRight.setSpeed(180); 
motorLeft.run(FORWARD); 
motorRight.run(FORWARD); 
} 
delay(100);  // **Function** to pause execution for 100 milliseconds 
}		
