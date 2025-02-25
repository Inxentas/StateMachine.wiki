Writing your own StateMachines comes with a few caveats and tricks. Let's go through an example together.

`using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;

public class NavMeshEntityDrone : NavMeshEntity
{
    #region # SETTINGS

    [Header("DRONE SETTINGS")]
    [Tooltip("The maximum height this drone oscillates while moving, which is done by applying Mathf.PingPong() on the agent.baseOffset.")]
    [Range(0, 1)] public float hoverHeight = 0.2f;
    [Tooltip("The rate at which the Drone oscillates while moving, which is a multiplier for Time.time and input into Mathf.PingPonmg().")]
    [Range(0, 1)] public float hoverSpeed = 0.1f;
    [Tooltip("The rate at which the Drone updates it's rotation while moving, in lerp value towards target rotation.")]
    [Range(0, 1)] public float rotationSpeed = 0.4f;
    [Tooltip("The rate at which the Drone updates it's movement cycle and picks a new point, in seconds.")]
    [Range(0, 5)] public float updateSpeed = 1.0f;
    [Tooltip("The value used for the radius at which the Drone calculates new valid NavMesh positions.")]
    [Range(1, 100)] public float navPointDistance = 3;
    [Tooltip("The value used for the amount of points which the Drone calculates for new valid NavMesh positions.")]
    [Range(1, 360)] public int navPointQuantity = 16;
    [Tooltip("The minimum angle that the Drone must have on it's target before it will attempt to fire.")]
    [Range(0, 180)] public float minimumShootingAngle = 20.0f;
    [Tooltip("The minimum distance that the Drone must have on it's target before it will attempt to fire.")]
    [Range(0, 100)] public float minimumShootingDistance = 4.0f;
    [Tooltip("The WeaponData associated with this NavMeshEntity. Uses 'DefaultProjectile' as default input string.")]
    public WeaponData weaponData;

    #endregion

    private StateMachineDrone machine;

    #region # Overrides

    protected override void OnAwake()
    {
        base.OnAwake();
        this.machine = new StateMachineDrone(this);
        this.machine.SetState(machine.init);
    }
    protected override void OnUpdate()
    {
        base.OnUpdate();
        this.machine.Run();
    }
    public override void Kill()
    {
        base.Kill();
        ProjectileManager.spawn.Invoke("SimpleExplosion", this.transform.position, transform.forward);
        this.DestroyEntity();
    }

    #endregion

    public Vector3 GetDesiredPosition()
    {
        Vector3 value = transform.position;
        sensor.CalculateAll();
        if (this.sensor.navMeshPositionTarget != Vector3.zero)
        {
            List<Vector3> points = Rules.GeneratePointsOnCircle(this.sensor.navMeshPositionTarget, this.navPointDistance, this.navPointQuantity);
            List<Vector3> navPoints = Rules.FilterPointsByNavMesh(points, 5.0f);
            if (navPoints.Count > 0) { value = navPoints[Random.Range(0, navPoints.Count)]; }
        }
        return value;
    }
}

#region # STATE MACHINE

public class StateMachineDrone : StateMachine
{
    public NavMeshEntityDrone drone;
    public StateDrone_Init init;
    public StateDrone_Move move;
    public StateDrone_Aim aim;
    public StateDrone_Shoot shoot;
    public StateDrone_Recover recover;

    public StateMachineDrone(NavMeshEntityDrone drone)
    { 
        this.drone = drone;
        this.init = new StateDrone_Init(this);
        this.move = new StateDrone_Move(this);
        this.aim = new StateDrone_Aim(this);
        this.shoot = new StateDrone_Shoot(this);
        this.recover = new StateDrone_Recover(this);
    }
}
public class StateDrone : StateTimer
{
    public StateMachineDrone machineDrone { get { return this.machine as StateMachineDrone; } }
    public NavMeshEntityDrone drone { get { return this.machineDrone.drone; } }
    public StateDrone(StateMachineDrone machine) : base(machine) { }
}
public class StateDrone_Init : StateDrone
{
    public StateDrone_Init(StateMachineDrone machine) : base(machine) { }

    public override void OnStateUpdate()
    {
        base.OnStateUpdate();
        if (drone.sensor.distance2D < 10.0f)
        {
            this.machineDrone.SetState(machineDrone.move);
        }
    }
}
public class StateDrone_Move : StateDrone
{
    public StateDrone_Move(StateMachineDrone machine) : base(machine) { }

    public override void OnStateEnter()
    {
        base.OnStateEnter();
        this.duration = drone.updateSpeed;
        Vector3 position = this.drone.GetDesiredPosition();
        drone.agent.SetDestination(position);
        drone.agent.updateRotation = false;
    }
    public override void OnStateUpdate()
    {
        base.OnStateUpdate();
        drone.RotateToTarget(drone.rotationSpeed);
        drone.agent.baseOffset = Mathf.PingPong(Time.time * drone.hoverSpeed, drone.hoverHeight);

        if (timer > duration)
        {
            this.machineDrone.SetState(machineDrone.move);
        }

        if (drone.sensor.distance2D < drone.minimumShootingDistance)
        {
            if (drone.sensor.hasLos)
            {
                if (drone.sensor.angle < drone.minimumShootingAngle)
                {
                    this.machineDrone.SetState(machineDrone.aim);
                }
            }
        }
    }
}
public class StateDrone_Aim : StateDrone
{
    public StateDrone_Aim(StateMachineDrone machine) : base(machine) { }

    public override void OnStateEnter()
    {
        base.OnStateEnter();
        duration = 0.4f;
        drone.agent.SetDestination(drone.sensor.navMeshPositionSelf);
        drone.agent.updateRotation = false;
    }
    public override void OnStateUpdate()
    {
        base.OnStateUpdate();
        drone.agent.baseOffset = Mathf.PingPong(Time.time * drone.hoverSpeed, drone.hoverHeight);
        drone.RotateToTarget(drone.rotationSpeed * 0.5f);
        if (timer > duration)
        {
            this.machineDrone.SetState(machineDrone.shoot);
        }
    }
}
public class StateDrone_Shoot : StateDrone
{
    public StateDrone_Shoot(StateMachineDrone machine) : base(machine) { }

    public override void OnStateEnter()
    {
        base.OnStateEnter();
        this.duration = 0.2f;
        Debug.DrawRay(drone.transform.position + new Vector3(0, drone.agent.baseOffset, 0), drone.transform.forward * drone.sensor.distance2D, Color.red, duration);

        string projectileName = drone.weaponData ? drone.weaponData.particleName : "DefaultProjectile";
        ProjectileManager.spawn.Invoke(projectileName, this.drone.transform.position + new Vector3(0, 0.75f, 0), drone.transform.forward);
    }
    public override void OnStateUpdate()
    {
        base.OnStateUpdate();
        if(timer > duration)
        {
            this.machineDrone.SetState(machineDrone.recover);
        }
    }
}
public class StateDrone_Recover : StateDrone
{
    public StateDrone_Recover(StateMachineDrone machine) : base(machine) { }

    public override void OnStateEnter()
    {
        base.OnStateEnter();
        this.duration = drone.updateSpeed;
        Vector3 position = this.drone.GetDesiredPosition();
        drone.agent.SetDestination(position);
        drone.agent.updateRotation = false;
    }

    public override void OnStateUpdate()
    {
        base.OnStateUpdate();
        drone.RotateToTarget(drone.rotationSpeed);
        drone.agent.baseOffset = Mathf.PingPong(Time.time * drone.hoverSpeed, drone.hoverHeight);
        if (timer > duration)
        {
            this.machineDrone.SetState(machineDrone.move);
        }
    }
}

#endregion`