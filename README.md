# Automation-of-Garbage-Vehicle-
Built a comprehensive automated garbage vehicle with the help of Arduino. 
CODE FOR MOVING THE VEHICLE ON ITS LINE (LINE FOLLOWING ROBOT) and stops on an obstacle
// Pin Definitions
const int leftMotorIN1 = 5;
const int leftMotorIN2 = 6;
const int leftMotorENA = 3; // PWM for left motor
const int rightMotorIN3 = 9;
const int rightMotorIN4 = 10;
const int rightMotorENB = 11; // PWM for right motor
const int leftIR = A0; // Left IR sensor
const int rightIR = A1; // Right IR sensor
const int obstacleIR = A2; // Obstacle IR sensor
// Speed Control
const int baseSpeed = 150; // Base motor speed (0-255)
const int turnSpeed = 200; // Speed for turning
void setup() {
// Motor Pins
pinMode(leftMotorIN1, OUTPUT);
pinMode(leftMotorIN2, OUTPUT);
pinMode(leftMotorENA, OUTPUT);
pinMode(rightMotorIN3, OUTPUT);
pinMode(rightMotorIN4, OUTPUT);
pinMode(rightMotorENB, OUTPUT);
// IR Sensors
pinMode(leftIR, INPUT);
pinMode(rightIR, INPUT);
pinMode(obstacleIR, INPUT);
// Serial Monitor
Serial.begin(9600);
Serial.println("Line-following robot with obstacle detection ready!");
}

void loop() {
// Read IR Sensors
int leftSensor = digitalRead(leftIR);
int rightSensor = digitalRead(rightIR);
int obstacleSensor = digitalRead(obstacleIR);
// Debugging: Print sensor values
Serial.print("Left Sensor: ");
Serial.print(leftSensor);
Serial.print(" | Right Sensor: ");
Serial.print(rightSensor);
Serial.print(" | Obstacle Sensor: ");
Serial.println(obstacleSensor);
// Check for obstacle
if (obstacleSensor == LOW) {
// Obstacle detected: Stop motors
Serial.println("Obstacle detected by IR sensor! Stopping...");
stopMotors();
delay(100); // Wait and recheck
return; // Skip the rest of the loop until obstacle is cleared
}
// Decision-making based on line sensor values
if (leftSensor == LOW && rightSensor == LOW) {
// Both sensors on line: Move Forward
moveForward(baseSpeed, baseSpeed);
} else if (leftSensor == LOW && rightSensor == HIGH) {
// Left sensor on line: Turn Left
turnLeft(turnSpeed);
} else if (leftSensor == HIGH && rightSensor == LOW) {
// Right sensor on line: Turn Right
turnRight(turnSpeed);
} else {
// Both sensors off line: Stop
stopMotors();
}
delay(10); // Small delay for stability
}
// Motor Control Functions
void moveForward(int leftSpeed, int rightSpeed) {
analogWrite(leftMotorENA, leftSpeed);

analogWrite(rightMotorENB, rightSpeed);
digitalWrite(leftMotorIN1, HIGH);
digitalWrite(leftMotorIN2, LOW);
digitalWrite(rightMotorIN3, HIGH);
digitalWrite(rightMotorIN4, LOW);
}
void turnLeft(int speed) {
analogWrite(leftMotorENA, speed / 2); // Reduce speed for turning
analogWrite(rightMotorENB, speed);
digitalWrite(leftMotorIN1, LOW);
digitalWrite(leftMotorIN2, HIGH); // Left motor reverses
digitalWrite(rightMotorIN3, HIGH);
digitalWrite(rightMotorIN4, LOW);
}
void turnRight(int speed) {
analogWrite(leftMotorENA, speed);
analogWrite(rightMotorENB, speed / 2); // Reduce speed for turning
digitalWrite(leftMotorIN1, HIGH);
digitalWrite(leftMotorIN2, LOW);
digitalWrite(rightMotorIN3, LOW);
digitalWrite(rightMotorIN4, HIGH); // Right motor reverses
}
void stopMotors() {
analogWrite(leftMotorENA, 0);
analogWrite(rightMotorENB, 0);
digitalWrite(leftMotorIN1, LOW);
digitalWrite(leftMotorIN2, LOW);
digitalWrite(rightMotorIN3, LOW);
digitalWrite(rightMotorIN4, LOW);
}
CODE FOR ROBOTIC LIFTING MACHANISM FOR HANDS AND THE BACK SIDE BODY
#include <Servo.h>
// Pin Definitions
const int button1Pin = D2; // Push button 1 pin
const int button2Pin = D3; // Push button 2 pin
const int motor1IN1 = D5; // Motor 1 IN1 (for motor driver)
const int motor1IN2 = D6; // Motor 1 IN2 (for motor driver)
const int motor1Enable = D7; // Motor 1 Enable pin (PWM speed control)
const int motor2IN3 = D8; // Motor 2 IN3 (for motor driver)
const int motor2IN4 = D9; // Motor 2 IN4 (for motor driver)
const int servoPin = D1; // Servo motor signal pin
Servo myServo; // Servo motor object
bool sequence1Active = false; // Tracks button 1 press
bool sequence2Active = false; // Tracks button 2 press
void setup() {
// Button setup
pinMode(button1Pin, INPUT_PULLUP);
pinMode(button2Pin, INPUT_PULLUP);
// Motor setup
pinMode(motor1IN1, OUTPUT);
pinMode(motor1IN2, OUTPUT);
pinMode(motor1Enable, OUTPUT);
pinMode(motor2IN3, OUTPUT);
pinMode(motor2IN4, OUTPUT);
// Servo setup
myServo.attach(servoPin);
myServo.write(0); // Start servo at 0 degrees
// Serial Monitor
Serial.begin(9600);
Serial.println("System Ready. Press the buttons to start.");
}
void loop() {
// Sequence 1: Controlled by Button 1
if (digitalRead(button1Pin) == LOW && !sequence1Active) {
Serial.println("Button 1 Pressed! Starting sequence 1...");
sequence1Active = true;
delay(200); // Debounce delay
// 1. BO Motor 1 Forward

Serial.println("BO Motor 1: Forward for 1 second.");
digitalWrite(motor1IN1, HIGH);
digitalWrite(motor1IN2, LOW);
analogWrite(motor1Enable, 100); // Set speed
delay(1000); // Run for 1 second
analogWrite(motor1Enable, 0); // Stop motor
// 2. Servo Sweep: 0° to 130°
Serial.println("Servo: Sweeping from 0° to 130°...");
for (int angle = 0; angle <= 130; angle++) {
myServo.write(angle);
delay(30); // Smooth movement
}
myServo.detach(); // Deactivate Servo
Serial.println("Servo deactivated.");
// 3. BO Motor 1 Reverse
Serial.println("BO Motor 1: Reverse for 1 second.");
digitalWrite(motor1IN1, LOW);
digitalWrite(motor1IN2, HIGH);
analogWrite(motor1Enable, 100); // Set speed
delay(1000); // Run for 1 second
analogWrite(motor1Enable, 0); // Stop motor
// 4. BO Motor 1 Stop for 2 seconds
Serial.println("BO Motor 1: Stopped for 2 seconds.");
digitalWrite(motor1IN1, LOW);
digitalWrite(motor1IN2, LOW);
delay(2000);
// 5. BO Motor 1 Forward again and stop
Serial.println("BO Motor 1: Forward for 2 seconds.");
digitalWrite(motor1IN1, HIGH);
digitalWrite(motor1IN2, LOW);
analogWrite(motor1Enable, 100); // Set speed
delay(2000); // Run for 2 seconds
analogWrite(motor1Enable, 0); // Stop motor
// 6. Servo Sweep: 130° to 0°
Serial.println("Servo: Sweeping from 130° to 0°...");
myServo.attach(servoPin); // Reactivate Servo
for (int angle = 130; angle >= 0; angle--) {
myServo.write(angle);
delay(30); // Smooth movement

}
// 7. BO Motor 1 Reset to Initial Position
Serial.println("BO Motor 1: Returning to initial position.");
digitalWrite(motor1IN1, HIGH); // Move motor forward
digitalWrite(motor1IN2, LOW);
analogWrite(motor1Enable, 100); // Set speed
delay(1000); // Adjust timing to ensure motor returns
analogWrite(motor1Enable, 0); // Stop motor
digitalWrite(motor1IN1, LOW); // Ensure motor is completely stopped
digitalWrite(motor1IN2, LOW);
Serial.println("Sequence 1 complete. Press the button to start again.");
sequence1Active = false; // Ready for next button press
}
// Sequence 2: Controlled by Button 2
if (digitalRead(button2Pin) == LOW && !sequence2Active) {
Serial.println("Button 2 Pressed! Starting sequence 2...");
sequence2Active = true;
delay(200); // Debounce delay
// BO Motor 2 Forward
Serial.println("BO Motor 2: Forward for 2 seconds.");
digitalWrite(motor2IN3, HIGH);
digitalWrite(motor2IN4, LOW);
delay(2000);
// BO Motor 2 Stop for 1 second
Serial.println("BO Motor 2: Stopped for 1 second.");
digitalWrite(motor2IN3, LOW);
digitalWrite(motor2IN4, LOW);
delay(1000);
// BO Motor 2 Reverse
Serial.println("BO Motor 2: Reverse for 2 seconds to return to start.");
digitalWrite(motor2IN3, LOW);
digitalWrite(motor2IN4, HIGH);
delay(2000);
// Stop Motor 2
digitalWrite(motor2IN3, LOW);
digitalWrite(motor2IN4, LOW);
Serial.println("Sequence 2 complete. Press the button to start again.");
sequence2Active = false; // Ready for next button press
}
