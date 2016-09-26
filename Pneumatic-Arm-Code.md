Updated 9/26/16 3rd

```cpp
//////////////////////////////////////////////////////////
//                     Arm Widget Code                  //
//                     by Anna Kraemer                  //
//                   September 23, 2016                 //
//////////////////////////////////////////////////////////



#include "SpeedyStepper.h"
#include "RCServo.h"
#include "states.h"

namespace ROBOTARM {

	SpeedyStepper armStepper;
	RCServo talonServo;

	int microstepping = 4; 
	int transmission = 2;
	float speedInRps = .2;

	const byte stepperHomePin = 8;
	const byte talonPin = 23;
	const byte lowTowerPin = 24;
	const byte highTowerPin = 25; 
	const byte armPin = 10;
	
	float dialInfo;

//PORT MUST BE IN 1 UNLESS YOU WANT TO DIE
	void setup() {
	  armStepper.connectToPort(1);
	  armStepper.setStepsPerRevolution(200*microstepping*transmission);
	  armStepper.setSpeedInRevolutionsPerSecond(speedInRps);
	  armStepper.setAccelerationInRevolutionsPerSecondPerSecond (.25);
	  talonServo.connectToPin(talonPin, 1000, 2000, 0.0);
	  pinMode(stepperHomePin, INPUT_PULLUP);
	  pinMode(lowTowerPin, INPUT_PULLUP);
	  pinMode(highTowerPin, INPUT_PULLUP);
	  pinMode(armPin, OUTPUT);
	  events::moveToHome();

	}
	
	bool isBallInLower()
	{
	  return digitalRead(lowTowerPin) == LOW;
	}

	bool isBallInHigh()
	{
	  return digitalRead(highTowerPin) == LOW;
	}

	void loop() {
		if (stepperPosition.changed == true){
			dialInfo = stepperPosition.value;
			dialInfo = dialInfo - 
			armStepper.moveToPositionInRevolutions (dialInfo );
		}
	}

	void events::highToLow(){
	  events::moveToHighTower();
	  events::turnOnElectromagnet();
	  events::lowerArm();
	  delay(1000);
	  events::raiseArm();
	  delay(500);
	  events::moveToLowerTower();
	  events::lowerArm();
	  delay(2000);
	  events::turnOffElectromagnet();
	  delay(250);
	  events::raiseArm();
	  delay(500);
	}

	void events::lowToHigh(){
	  events::moveToLowerTower();
	  events::turnOnElectromagnet();
	  events::lowerArm();
	  delay(2000);
	  events::raiseArm();
	  delay(2000);
	  events::moveToHighTower();
	  events::lowerArm();
	  delay(1000);
	  events::turnOffElectromagnet();
	  delay(250);
	  events::raiseArm();
	  delay(500);
	}

	void events::moveToHome() {
	  // if the arm is down by default, lift it before moving
	  armStepper.enableStepper();
	  armStepper.moveToHomeInRevolutions(1, speedInRps, 1, stepperHomePin);
	  armStepper.setCurrentPositionInRevolutions(0);
	}

	void events::raiseArm() {
	  //If arm is up default
	  digitalWrite(armPin, LOW);
	}

	void events::lowerArm() {
	  //If arm is up default
	  digitalWrite(armPin, HIGH);
	}

	void events::turnOnElectromagnet() {
	  talonServo.setServoPosition(1);
	  
	}

	void events::turnOffElectromagnet() {
	  talonServo.setServoPosition(0);
	}

	void events::moveToHighTower() {
	  events::raiseArm();
	  armStepper.enableStepper();
	  armStepper.moveToPositionInRevolutions(-0.75); 
	}

	void events::moveToLowerTower() {
	  armStepper.enableStepper();
	  armStepper.moveToPositionInRevolutions(-0.58); // determine the value here
	}
	
	void events::disableStepper(){
	 armStepper.disableStepper();
	} 
	
	//UI imput from 135-405
	//Casting UI imput to 0-1
	void events::moveArm(){
	 dialInfo = stepperPosition.value;
	 dialInfo = dialInfo - 135;
	 dialInfo = dialInfo / 270;
	 armStepper.moveToPositionInRevolutions(dialInfo);
	}
}
```