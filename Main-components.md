# Terminology, overview of classes

## Node & Task

**Node, Task** - leaf nodes of behavior tree, they represent basic AI functionality (example: change stance, move, generate random number).

**AITaskScripted** - base class of all scripted nodes.

## Behavior trees
`AI/BehaviorTrees/Chimera/Soldier/Soldier.bt` - behavior tree of Soldiers.

`AI/BehaviorTrees/Chimera/Group/Group.bt` - behavior tree of Groups.

## Actions

**Action** - higher level concept of AI logic (example: attack someone, investigate something). Each action has a corresponding behavior tree which runs when that action is being executed.

**SCR_AIActionBase** - base Action class.

**Behavior** - Action of a Soldier AI Agent, extends SCR_AIActionBase.

**SCR_AIBehaviorBase** - base class for all Behaviors.

**Activity** - Action of a Group AI agent.

**SCR_AIActivityBase** - base class for all Activities, extends SCR_AIActivityBase.

## Utility Component

Utility component is attached to agents and decides what **action** agent is going to perform based on **priority** of actions.

**SCR_AIBaseUtilityComponent** - base utility component class.

**SCR_AIUtilityComponent** - utility component of Soliders.

**SCR_AIGroupUtilityComponent** - utility component of Groups.

## Messages
Messages are sent between agents through **AICommunicationComponent**.

**SCR_AIMessageBase** - base class of AI messages.

Messages typically have a **Reaction** class associated with them.

**Reaction** - class which implements what happens when agent reacts to specific message.

**SCR_AIReactionBase** - root class for reactions.

**Danger events** are messages pushed from C++ side about some events in the world.

**AIDangerEvent** is the danger event class, **EAIDangerEventType** are danger event types.
