Enemies need several configurations in the Unity Editor to work properly, an enemy needs:

![Enemy components in Unity Editor](https://github.com/arenas23/final/blob/Felipe/Wiki_media/Enemy_Components.jpg)

* Animator
* Capsule collider
* Nav Mesh Agent
* Enemy Health (Script)
* State Machine (Script)
* Enemy (Script)
* Enemy Attack Prueba (Script)

Enemies are controlled with a State Machine design pattern, there are just 3 states in the current implementation, but it is highly scalable. The diagram for the enemies is this:

![State Machine Design](https://github.com/arenas23/final/blob/Felipe/Wiki_media/Enemy_State_Machine.jpg)

Here are the description for the scripts that the enemies use:

### **BaseState.cs**
Is an abstract class to be implmented for all states, it provides the basic functionality _Enter()_ as _Start()_, _Do()_ as _Update()_ and _Exit()_ as _OnDisable()_ methods. It can be modified to suffice all needs in the future.

### **StateMachine.cs**
Handles the transition between states, changes the current active state to a new state. If there is an existing active state, it exits that state before changing. Sets the new state as the active state, assigns the state machine reference and enemy reference to the new state, then calls the new state's Enter method.

### **Enemy.cs**
Is the main controller of the enemy, has all the variables that represent the enemy. The function _CanSeePlayer()_ identifies if the player is in sight of the enemy and triggers the **Attack** state

### **PatrolState.cs**
Default State of the enemy, it moves the enemy along a predefined path in enemy.path (GameObject), waits a certain amount of time before moving to the next waypoint.

### **AttackState.cs**
Triggers the _Shoot_ function, which triggers _ShootAmmo_ in EnemyAttackPrueba.cs, and also moves slightly the character between shots. When the player is out of sight for more than a certain time it changes to **Search** state.


### **SearchState.cs**
After a certain time of losing sight of the player, it moves the enemy to the last known position of the player, and if it can't find it changes to **Patrol** state.


### **EnemyAttackPrueba.cs**
Handles the object pooling for the bulltes and their usage in ShootAmmo.

