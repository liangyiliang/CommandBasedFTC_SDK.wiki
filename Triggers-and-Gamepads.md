# Introduction
A robot needs to be able to respond to driver controls, namely gamepad inputs. CommandBasedFTC is a declarative programming framework, where the programmer only "binds" button actions to robot commands, instead of having to process the cumbersome `if ... else` statements as in "if this button is pressed, run the motors. If not, stop the motors." Binding gamepad button actions to robot commands is done through the `Trigger` class.

# Creating a `Trigger`
A trigger represents something that has a state, and that does "something" according to its current state and how the state has changed. For example, a gamepad button is a trigger. It has a state: whether or not it is pressed down. When that state changes (from pressed to not pressed; from not pressed to pressed; etc.), a command should be executed. 

A `Trigger` can be created in two ways:
1. Constructor
2. Creating `Trigger`'s subclass.

## Constructor
`Trigger`'s constructor takes one parameter: a `BooleanSupplier` object. `BooleanSupplier` is an interface that represents a method that returns a `boolean`. For example, 
```
Trigger trigger = new Trigger(() -> gamepad1.left_bumper);
```
creates a trigger that monitors the left bumper of the first gamepad. 

## Deriving a `Trigger` subclass
`Trigger` also has a default constructor that is equivalent to `new Trigger(() -> false)`, i.e. a never-active trigger. However, it also has a `get()` method that can be overrode in a subclass. If `get()` is overrode, whether the `Trigger` is triggered will entirely depend on the return value of the `get()` method. For example,
```
Trigger trigger = new Trigger() {
    @Override
    public boolean get() {
        return true;
    }
}
```
creates a trigger that is always active.

# Binding commands to triggers
We have learned to create a trigger, but we need to also know how to assign commands to the triggers. Defined in the `Trigger` class are many useful methods to bind commands. These methods take in a `Command` object.

A few clarifications: whether a trigger is active or inactive is dependent on its `get()` method implementation. By default, `get()` returns the value of the stored `BooleanSupplier`. However, if `get()` is overrode in a subclass, then whether the trigger is active or inactive depends on whatever is written in the `get()` implementation in the subclass.

All of these bindings will automatically schedule a command when a certain trigger activation event occurs - however, each binding has different specific behavior. 
Here are the available bindings:
* `whenActive` / `whenPressed`

    This binding schedules a command whenever a trigger changes from inactive to active (when a button is initially pressed).

* `whileActiveContinuous` / `whileHeld`

    This binding schedules a command repeatedly while a trigger is active (or, accordingly, while a button is held), and cancels it when the trigger becomes inactive (or when the button is released). 

* `whileActiveOnce` / `whenHeld`

    This binding schedules a command when a trigger changes from inactive to active (or, accordingly, when a button is initially pressed) and cancels it when the trigger becomes inactive again (or the button is released). The command will not be re-scheduled if it finishes while the trigger is still active.

* `whenInactive` / `whenReleased`

    This binding schedules a command when a trigger changes from active to inactive (or, accordingly, when a button is initially released).

* `toggleWhenActive` / `toggleWhenPressed`

    When the trigger changes from inactive to active, this binding schedules the command if it's currently unscheduled, and unschedules the command if it is currently scheduled. One can use this feature to flip the robot direction with a button, for example.

* `cancelWhenActive` / `cancelWhenPressed`

    This binding cancels a command when a trigger changes from inactive to active (or, accordingly, when a button is initially pressed).

# Composing two triggers
Note that the binding method return `Trigger` objects, so trigger bindings can be chained. For example,
```
button.whenPressed(new CommandA())
      .whenReleased(new CommandB());
```
first binds "pressed" to `CommandA` and then binds "released" to `CommandB`.

Triggers also support logical connectives, with `and`, `or`, and `not` methods. For example, `buttonA.and(buttonB)` is a trigger that will only be active when both `buttonA` and `buttonB` are active. Hence, see this example.
```
(buttonA.not().and(buttonB)).or(buttonC)
```
denotes a trigger that is active
* when buttonA is not active and buttonB is active, or
* when buttonC is active.

You can assign commands to composed triggers, too. For example, 
```
(buttonA.and(buttonB)).whenPressed(new FooCommand());
```
means that when both `buttonA` and `buttonB` are pressed, `FooCommand` will be scheduled and executed.

### Personal thoughts on command composition
I hope either FTC can be programmed in C++, or Java can support operator overloading. Operator overloading would allow me to overload the `&&`, `||`, and `!` for `Trigger` objects so that I can simply write `(buttonA && buttonB).whenPressed(...)` or `(!buttonA && buttonB) || buttonC`, reducing the parenthesis by so much. But now I am stuck with Java. :disappointed: 
Update: of course, I could have used Java Native Interface, but I am too lazy.

# Gamepad in CommandBasedFTC
Even though FTC has already provided us with a `Gamepad` class, its buttons are only represented by `boolean` variables, not `Trigger`s. Therefore, this framework has included a Command-based wrapper of the `Gamepad` class. To reduce typing, it's named `Gp`. `Gp` has everything you would need in terms of gamepad buttons. All `pressable` buttons are now `Trigger`s, while the gamepad elements with numerical values (gamepad "triggers" and sticks) all remain `double` values. 

Suppose `gp1` is a gamepad. Then you can call `gp1.x()` and get a `Trigger` that is only active when gamepad button "x" is pressed. Since what's returned is a `Trigger`, you can assign commands just as said above.
```
gp1.x().whenPressed(new DoSomethingCommand());
```
You can still call `gp1.left_stick_y()` to get the `double` value for left stick y-axis.
## Initializing a `Gp`
You won't need to manually initialize a `Gp` if you are deriving your `OpMode`s from `CommandBasedAuto` and `CommandBasedTeleOp` in package `org.commandftc.opModes`. They are already done for you: variables `gp1` and `gp2` are initialized with FTC's `gamepad1` and `gamepad2`.

In case you aren't using these provided `OpMode` bases, and you want to create your own Command-based `OpMode`s (why would you?) you can create the `Gp` objects using its constructor that takes an object of the official FTC `Gamepad` class from package `com.qualcomm.robotcore.hardware.Gamepad`.