# Introduction
A command represents a behavior of a robot, or, more precisely, the behavior of subsystem / subsystems. A command usually contains some subsystems used by this command. A command, upon scheduling by the `CommandScheduler`, will have three stages:
1. initialization stage: setting things up
2. execution stage:
3. ending stage

These stages are represented in the `Command` abstract class (by the `init()`, `execute()`, and `end()` methods, respectively), from which all other commands must derive and override, as needed, the different stages. Furthermore, a command will sometimes need to override the `isFinished()` function that returns a `boolean` to tell the `CommandScheduler` whether to end that command. In short, when the `CommandScheduler` schedules a command, it does the following
1. Add the command into a list of scheduled commands.
2. Run the command's `init()` method
3. If `command.isFinished()` returns false, then call the command's `execute()` method.
4. Otherwise, call the command's `end()` method and remove the command from the list of scheduled commands.

Note that steps 3 and 4 are repeated as needed.

# A simple `Command`: `DriveForwardTimeCommand`
The following `Command` makes use of the `Drivetrain` subsystem introduced in section `Subsystems`. The goal of this command is to drive forward for a specified number of seconds with a specified power.
```
// DriveForwardTimeCommand.java
package org.firstinspires.ftc.teamcode.commands;
import com.qualcomm.robotcore.util.ElapsedTime;
import org.commandftc.Command;
import org.firstinspires.ftc.teamcode.subsystems.Drivetrain;
public class DriveForwardTimeCommand extends Command {
    private Drivetrain dt;            // Subsystem

    private ElapsedTime timer;
    private double targetSeconds;
    private double power;

    public DriveForwardTimeCommand(Drivetrain drivetrain, double target, double power) {
        dt = drivetrain;
        addRequirements(dt);

        timer = new ElapsedTime();
        targetSeconds = target;
        this.power = power;
    }
    @Override
    public void init() {
        dt.tankDrive(0,0);
        timer.reset();
    }
    @Override
    public void execute() {
        dt.tankDrive(power, power);
    }
    @Override
    public void end() {
        dt.tankDrive(0,0);
    }
    @Override
    public boolean isFinished() {
        return timer.seconds() >= targetSeconds; // If current time is greater than target, we are done.
    }
}
```
There are a few things to keep note of.
* It's best practice to pass the subsystems needed into the command via the constructor. This technique is called "dependency injection" and is used to reduce global variables.
* The `init()` method should always initialize the subsystems to its desired initial state. For a timer-based command, it usually means to reset the timer to zero. 
* Do expect the `execute()` method to be executed again, again, again, ..., and again, until `isFinished()` returns true. Therefore, you shouldn't put time-consuming statements in it.
* The `end()` method should always do something that stop the robot from moving.

# Command Requirements
In the constructor, you should always use `addRequirements` method that takes an arbitrary number of `Subsystem`s and add them into the "requirements" of the command. If the requirements are added, the CommandScheduler will throw an exception (and will not schedule a command) if the requirements are not met (i.e. a Subsystem is not registered by the OpMode). This makes programming safer.

# Another example with encoders.
Suppose we have the following `LowerRobotCommand` that uses a subsystem `Elevator`. An `Elevator` has methods `raise()`, `lower()`, `stop()`, and `getEncoderPosition()`. 
```
// LowerRobotCommand.java
package org.firstinspires.ftc.teamcode.commands;
import org.commandftc.Command;
import org.firstinspires.ftc.teamcode.subsystems.Elevator;
public class LowerRobotCommand extends Command {
    private Elevator elevator;
    private final int targetPosition = 10000; // dummy value.

    public LowerRobotCommand(Elevator elev) {
        elevator = elev;
        addRequirements(elevator);
    }

    @Override
    public void execute() {
        elevator.lower();
    }

    @Override
    public void end() {
        elevator.stop();
    }

    @Override
    public boolean isFinished() {
        return elevator.getEncoderPosition() > targetPosition;
    }
}
```
As seen, `isFinished()` is only true when we have exceeded the `targetPosition`, i.e. when `CommandScheduler` should call `end()` automatically.

# Default commands - once again.
In the Subsystems section, we have talked about using the `periodic` method of `Subsystem` to define default commands. However, if you have multiple multiple different default commands, and will choose one as the default command as needed by the program in runtime, we can't really go back to change the `periodic` method implementation while the code is running.
That's when the `setDefaultCommand` function of `Subsystem` (with one `Command` parameter) comes in handy. It sets the default command (obviously, as its name implies) of a subsystem.

# Never-Finishing Commands
Sometimes, we would want a command to keep on running forever, with no "ending conditions", until we turn off the `OpMode`. For example, a complex "driver assist" program would require the command to always keep track of the driver's operations. We can do it in our case - just make `isFinished()` always return false. 

Don't worry - it's safe. The CommandScheduler's execution of commands is dependent on whether the `OpMode` is active or not (if you are using `CommandBasedTeleOp` and `CommandBasedAuto` - otherwise you need to manually set it in `CommandScheduler`'s interface). 

# A Useful Command: `Wait`
The following command is something I find useful. It doesn't do anything, but waits for a specified number of seconds before `isFinished()` returns true.
```
package org.firstinspires.ftc.teamcode.commands;

import com.qualcomm.robotcore.util.ElapsedTime;

import org.commandftc.Command;

public class WaitCommand extends Command {
    private ElapsedTime timer;
    private double targetSeconds;

    public WaitCommand(double targetSeconds) {
        timer = new ElapsedTime();
        this.targetSeconds = targetSeconds;
    }

    @Override
    public void init() {
        timer.reset();
    }

    @Override
    public boolean isFinished() {
        return timer.seconds() >= targetSeconds;
    }
}
```
You may be surprised to see that I didn't override the `init` and `execute` methods. The reason is that in `Command` class, these methods already have "default" behaviors of doing nothing, so we don't need to override them.
