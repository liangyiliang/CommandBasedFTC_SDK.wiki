# Introduction
This framework has provided with teams two classes, `CommandBasedAuto` and `CommandBasedTeleOp`, from which team-specific `OpMode`s should derive. Everything that can distract programmers from writing real robot-related codes, such as looping, scheduling commands, etc., are all abstracted away in these superclasses. 

# Writing a Command-based Autonomous Program
The following is a sample autonomous program that lowers the robot to the platform, and drives forward for 2 seconds.

```
// ExampleAuto.java
package org.firstinspires.ftc.teamcode;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import org.commandftc.Command;
import org.commandftc.RobotUniversal;
import org.commandftc.opModes.CommandBasedAuto;
import org.firstinspires.ftc.teamcode.commands.DriveForwardTimeCommand;
import org.firstinspires.ftc.teamcode.commands.LowerRobotCommand;
import org.firstinspires.ftc.teamcode.subsystems.Drivetrain;
import org.firstinspires.ftc.teamcode.subsystems.Elevator;

@Autonomous(name="CommandBasedAutoExample", group ="CBExample")
public class ExampleAuto extends CommandBasedAuto {
    private Drivetrain dt;
    private Elevator elev;

    @Override
    public void plan() {
        dt = new Drivetrain();
        elev = new Elevator();

        addSubsystems(dt, elev);
        setAutoCmd(Command.makeSequential(
                new LowerRobotCommand(elev),
                new DriveForwardTimeCommand(dt, 2, 1.0)
        ));
    }
}
```
That's it. Steps:
1. Derive a class off the `CommandBasedAuto` class
2. Declare the `Subsystem` objects.
3. In the plan() method:
    1. Initialize the subsystems.
    2. Add the subsystems by calling `CommandBasedAuto`'s `addSubsystems(...)` method.
    3. Create the autonomous command (must be a single command, can be composite commands) and call CommandBasedAuto`'s `setAutoCmd` method with the created command as an argument.

Done. You only need to override the `plan()` method. When you press "Init" on the Driver station, the framework automatically runs the `plan()` method and schedules your autonomous command. When you press the "Start" triangle button, the framework automatically controls the loopings to run through your autonomous code. When you press the "Stop" square button, the framework unschedules all commands.

# Writing a Command-based Tele-op program
Here is an example tele-op program that drives the robot using left and right sticks, and lowers the elevator when "b" is held, and raises the elevator when "a" is held. 
```
// ExampleTeleOp.java
package org.firstinspires.ftc.teamcode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import org.commandftc.RobotUniversal;
import org.commandftc.RunCommand;
import org.commandftc.opModes.CommandBasedTeleOp;
import org.firstinspires.ftc.teamcode.subsystems.Drivetrain;
import org.firstinspires.ftc.teamcode.subsystems.Elevator;


@TeleOp(name="CommandBasedTeleOpExample", group ="CBExample")
public class ExampleTeleOp extends CommandBasedTeleOp {
    private Drivetrain dt;
    private Elevator elev;

    @Override
    public void assign() {
        dt = new Drivetrain();
        elev = new Elevator();
        elev.setDefaultCommand(new RunCommand(() -> elev.stop(), elev));
        dt.setDefaultCommand(new RunCommand(() -> dt.tankDrive(gp1.left_stick_y(), gp1.right_stick_y()), dt));

        addSubsystems(dt, elev);

        gp1.a().whileHeld(new RunCommand(() -> elev.raise(), elev));
        gp1.b().whileHeld(new RunCommand(() -> elev.lower(), elev));
    }
}
```
Here is the process.
1. Create a subclass of the `CommandBasedTeleOp` class
2. Declare all the `Subsystem` objects
3. Override the `assign()` method to do the following.
    1. Initialize the subsystems.
    2. Set default commands as needed.
    3. Call `addSubsystems` to register all subsystems.
    4. Bind all the buttons needed to their respective commands.

Once again, the processes of initializing, looping, ending, etc. are all abstracted away by the `CommandBasedTeleOp` class. Note that Command-based gamepad objects (`Gp` class) has already been declared and assigned in the `CommandBasedTeleOp`.

# Customized `OpMode`s
Advanced users may want to write their own Command-based `OpMode`s. In this case, I strongly recommend you to look through the source code of the two provided `OpMode` base classes. 