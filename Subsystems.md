# Introduction
A subsystem is a basic unit of organization of a command-based robot. It's an abstraction of what's in the robot and what can the robot do. It "encapsulates" the hardware from the rest of the robot code, and restricts direct access to the hardware (which can easily break the robot, e.g. burning out a servo.)

Subsystems generally contain two parts:
1. Some hardware components, like `DcMotor`s
2. Some actions that this subsystem can do, like `liftRobot`.
Furthermore, it can also have "default actions" that execute whenever the subsystem is free (not doing any other task).

# Simple Example
As an example, let's make a simple drivetrain with two motors, named `lDrive` and `rDrive`. Then, a drivetrain code might look like this.
```
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorSimple;

import org.commandftc.Subsystem;

import static org.commandftc.RobotUniversal.hwMap;

public class Drivetrain extends Subsystem {
    private DcMotor lDrive, rDrive;

    public Drivetrain() {
        lDrive = hwMap.get(DcMotor.class, "ld");
        rDrive = hwMap.get(DcMotor.class, "rd");
        rDrive.setDirection(DcMotorSimple.Direction.REVERSE);
    }

    public void tankDrive(double left, double right) {
        lDrive.setPower(left);
        rDrive.setPower(right);
    }
}
```
Yup! This is a subsystem. Note that any subsystems must be a subclass of the Subsystem class in package `org.commandftc`. For now, ignore the `hwMap` used. See the `RobotUniversal` section for explanation.
This drivetrain has a method, `tankDrive` that takes two `double` values and sends the values to the corresponding motors.

# Default actions
Sometimes, we want the subsystems to have "default actions" that, if it's not occupied, the default action is executed. For example, if we have an "elevator" that lifts the entire robot up (with a motor), we would want the motor to "stop" unless it has been given instructions to lift the robot up. We have two methods.
## `periodic()` method
You can override the `periodic()` from class `Subsystem` to achieve the goal. See the following more-complex `Elevator` subsystem.
```
// Elevator.java
package org.firstinspires.ftc.teamcode.subsystems;

import com.qualcomm.robotcore.hardware.DcMotor;
import org.commandftc.Subsystem;
import static org.commandftc.RobotUniversal.hwMap;

public class Elevator extends Subsystem {
    private DcMotor _elevMotor;

    public Elevator() {
        _elevMotor = hwMap.get(DcMotor.class, "elev");
        _elevMotor.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
    }
    
    @Override
    public void periodic() {
        stop();
    }

    public void lower() {
        _elevMotor.setPower(-1);
    }

    public void raise() {
        _elevMotor.setPower(1);
    }

    public void stop() {
        _elevMotor.setPower(0);
    }

    public int getEncoderPosition() {
        return _elevMotor.getCurrentPosition();
    }
}
```
See that we override the `periodic()` method. The `CommandScheduler` will call the `periodic` method of each subsystems periodically (hence the name `periodic()`) as needed. Note that periodic actions and default actions won't be called when this subsystem is occupied with another command.

## `setDefaultCommand()` method
We will learn about `Command`s and `setDefaultCommand()` in more details in the "`Command`" section, but we will briefly go over it. 
The `Subsystem` class has method `setDefaultCommand()` that takes a `Command` object and sets it as the default command for the subsystem. This method can be called from inside the subclass (e.g. `Elevator`) or from outside the class, when you write `OpMode`s.