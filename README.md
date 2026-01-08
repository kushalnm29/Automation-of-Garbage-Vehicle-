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
