# Introduction
An individual command is very powerful at accomplishing a large variety of tasks, but if we have a lot of them, it would be very cumbersome. For example, if we want the robot to drive from point A to point B, and then drive from point B to point C, then we would need to create a new command and write a bunch of code. Yikes!

A composite command is a command that is made up of multiple sub-commands. You can tell them to happen sequentially (one after another) or in parallel (multiple commands happening at the same time.) These different types of composite commands have different `java` classes and can be summarized by the following list. 
* `SequentialCommand`: the sub-commands run sequentially.
* `ParallelWaitCommand`: the sub-commands run simultaneously, ending when all sub-commands have ended.
* `ParallelFirstCommand`: the sub-commands run simultaneously, ending when any one of the sub-commands have ended.
* `ParallelSpecifiedCommand`: the sub-commands run simultaneously, ending when the specified "sentinel" command ends.

# Usage
Each composite command can be created using different ways.
1. Calling their respective constructors. The constructors take in an arbitrary number of `Command`s. Note that `ParallelSpecifiedCommand` has an extra parameter of the "sentinel" command.
2. Calling the static factory methods in `Command`. For example, `Command.makeSequential` takes in the same parameter as the constructor. Therefore, you can write `Command.makeParallelWait(command1, command2, command3, /* however many others*/)`.
3. Create an empty command, and later add commands into it. The constructor, taking an arbitrary number of `Command`s, already takes care of this case. Add commands by using the `addCommand` function.
4. Using the "conjunction" methods. These methods provide an intuitive way to add commands together. There are the following methods:
    * `andThen`: creates a SequentialCommand
    * `also`: creates a ParallelWaitCommand
    * `whileUntilLeft`: creates a ParallelSpecifiedCommand that ends when the caller (left command) ends
    * `whileUntilRight`: creates a ParallelSpecifiedCommand that ends when the other command ends
    * `whileUntilEither`: creates a ParallelFirstCommand
    
    Some examples are:
    1. `command1.andThen(command2)` returns a command that runs `command1` before `command2`
    2. `command3.also(command4)` returns a command that runs `command3` and `command4` at parallel, ending when both have ended.
    3. `command5.whileUntilLeft(command6)` returns a command that runs `command5` and `command6` at parallel, ending all when `command6` ends.
    
# Polymorphism - Chaining Compositions
It's important to note that the composite commands are commands themselves (subclasses of `Command`), so they can be composited again. For example, if we want the robot to first move forward 30 inches, then turn around while opening its arm, then the command can be written like this:
```
Command cmd = new MoveForwardCommand(drivetrain, 30).andThen(new OpenArmCommand(arm).also(new TurnAroundCommand(drivetrain)));
```
or
```
Command forward = new MoveForwardCommand(drivetrain, 30);
Command openArm = new OpenArmCommand(arm);
Command turnAround = new TurnAroundCommand(drivetrain);

Command composite = forward.andThen(openArm.also(turnAround));
```
# Just To Show Off Its Versatility
Consider three commands, `CommandA`, `CommandB`, and `CommandC`. `CommandA` takes 5 seconds, `CommandB` takes 10 seconds, and `CommandC` takes 6 seconds. Suppose now we want to composite a command like this timeline.
![ExampleTimeline](https://github.com/liangyiliang/CommandBasedFTC_SDK/blob/master/doc/compositeexample.png) 

This can easily be done. Recall the `WaitCommand` we made in the "Command" section that doesn't do anything, but ends at a specified number of seconds. Let's use that!

The new command would be
```
commandA.andThen(commandB).also(new WaitCommand(7).andThen(commandC));
```

That's amazing, eh?