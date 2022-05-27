# Node & Task

**Node, Task** - leaf nodes of behavior tree, they represent basic AI functionality (example: change stance, move, generate random number).

**AITaskScripted** - base class of all scripted nodes.


# Behavior Trees
`AI/BehaviorTrees/Chimera/Soldier/Soldier.bt` - behavior tree of Soldiers.

`AI/BehaviorTrees/Chimera/Group/Group.bt` - behavior tree of Groups.


# Utility Component

Utility component is the central part of our AI. It is attached to agents and decides what **action** agent is going to perform by choosing the action with highest **priority value**.

**SCR_AIBaseUtilityComponent** - base utility component class.

**SCR_AIUtilityComponent** - utility component of Soliders.

**SCR_AIGroupUtilityComponent** - utility component of Groups.


# Actions

**Action** - higher level concept of AI logic (example: attack someone, investigate something). Each action has a corresponding behavior tree which runs when that action is being executed. Different actions have different **priority** (float).

**SCR_AIActionBase** - base Action class.

**Behavior** - Action of a Soldier AI Agent, extends SCR_AIActionBase.

**SCR_AIBehaviorBase** - base class for all Behaviors.

**Activity** - Action of a Group AI agent.

**SCR_AIActivityBase** - base class for all Activities, extends SCR_AIActivityBase.


# Messages
Messages are sent between agents through **AICommunicationComponent**.

**SCR_AIMessageBase** - base class of AI messages.

Messages typically have a **Reaction** class associated with them.

**Reaction** - class which implements what happens when agent reacts to specific message.

**SCR_AIReactionBase** - root class for reactions.

**Danger events** are messages pushed from C++ side about some events in the world.

**AIDangerEvent** is the danger event class, **EAIDangerEventType** are danger event types.


# Everything Connected Together

Many AI behaviors follow the following pattern:
- A **Message** is received.

Example: grenade has landed, we receive `AIDangerEvent` message with type `EAIDangerEventType.Danger_GrenadeLanding`.

- Message **Reaction** is executed.

`SCR_AIDangerReaction_GrenadeLanding`.

- In the Reaction a new Behavior is created and added to **Utility** component:

```
SCR_AIMoveFromDangerBehavior behavior = new SCR_AIMoveFromDangerBehavior(utility, false, grenadePos);
utility.AddAction(behavior);
```

- Utility component chooses the new behavior.

Utility Component periodically chooses action with highest priority. Priority of MoveFromDanger is higher than all other current behaviors, so this behavior is executed, and previous behavior and its behavior tree is aborted.

- The behavior tree runs and completes or fails the action

Once the behavior tree associated with `SCR_AIMoveFromDangerBehavior` has finished running, it **completes** the action through CompleteAction node in behavior tree.

- Utility Component removes the completed action and chooses another action to execute.

At this point there is probably still the remaining action which was interrupted by the event because it had lower priority.