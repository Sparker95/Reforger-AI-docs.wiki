# Terminology and basic classes

## Node & Task

**Node, Task** - leaf nodes of behavior tree, they represent basic AI functionality (example: change stance, move, generate random number).

**AITaskScripted** - base class of all scripted nodes.

## Actions

**Action** - higher level concept of AI logic (example: attack someone, investigate something).

**SCR_AIActionBase** - base Action class.

**Behavior** - Action of a Soldier AI Agent, extends SCR_AIActionBase.

**SCR_AIBehaviorBase** - base class for all Behaviors.

**Activity** - Action of a Group AI agent.

**SCR_AIActivityBase** - base class for all Activities, extends SCR_AIActivityBase.

## Messages
Messages are sent between agents through **AICommunicationComponent**.

