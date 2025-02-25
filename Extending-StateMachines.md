Writing your own StateMachines comes with a few caveats and tricks. Let's go through an example together. This is an extention of the StateMachine, that takes a Drone (basically a GameObject with a NavMeshAgent and a Sensor) as an argument in it's constructor.

`public class StateMachineDrone : StateMachine {}`

We should create a constructor that both satisfies the compiler, as well as taking into account we'll need a couple of references down the line. We will inherit from StateTimer.

`public class StateDrone : StateTimer
{
    public StateMachineDrone machineDrone { get { return this.machine as StateMachineDrone; } }
    public NavMeshEntityDrone drone { get { return this.machineDrone.drone; } }
    public StateDrone(StateMachineDrone machine) : base(machine) { }
}`