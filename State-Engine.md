#State Engine
The `State Engine` is an implementation of a [State Machine](https://en.wikipedia.org/wiki/Finite-state_machine). This State Machine, unlike last year's, is designed around two key concepts: __simplicity__ and __reusability__. The overall goal of the State Engine is to break up autonomous code into small chunks, all completely independent of each other. One can then take these parts and piece them together to create an autonomous program in as little time as possible!

## Example Usage
Let's say, for simplicity's sake, there's 4 states: `drive_diagonal`, `score_beacon`, `follow_line`, and `strafe_sideways`.

An example OpMode in which the Robot drives to the first beacon, scores it, then drives to the second beacon and scores it would be laid out as follows:

1. `drive_diagonal`
2. `follow_line`
3. `score_beacon`
3. `strafe_sideways`
4. `follow_line`
5. `score_beacon`

Notice how states are re-used. The purpose of this state (over last year's) engine is that our code is modularized as much as possible.

## Implementing
Implementing the State Engine is simple. Instead of extending `OpMode` or `LinearOpMode`, extend `StateEngine`. Instead of overriding `loop()` and `init()`, just override `setStates()`.

An example class is as follows:

    public class StateEngineTest extends StateEngine{
        @Override
        public void setStates() {
             // Register states here
        }
    }
__NOTE:__ Code that is normally called in the init method of the opmode (RobotHardware declarations, sensor declarations) should be called in `setup()`.

### "Queueing" States
States are queued by adding them to the `states` array. To queue a state to be run first, index `0` of the `states` array will be set. The states will then be executed by their array index.

Example:

    public class StateEngineTest extends StateEngine {
        @Override
        public void setStates() {
            states[0] = new CustomState(); // Executed first
            states[1] = new CustoState(); // Executed after the previous finishes
        }
    }
## The State
To create a state, create a new Java class and extend State.

Example:
    
    public class BareBonesState extends State {
        @Override
        public void exec() {
            // Code you want to run here
        }
    }
In `exec()` put the code you want ran when the state executes. You can also override `init()` to do any set-up tasks. Init is run when the user taps `INIT` on the driver station.

### Init()
This method is called when the user clicks `INIT` on the driver station app. Items that are only required for one specific state (e.g sensors) should be initialized here. You can access the parent opmode through the `opmode` variable.

### Finishing States
When a state is finished executing, call `finish()` in the state. This will mark the state as finished and on the next tick of the machine, advance to the next state

__IMPORTANT:__ `exec()` is called in a loop for as long as the state is active. If you forget to finish a state, it __WILL RUN FOREVER__
