# Trigger activators
Trigger activators are scripts that allow you to perform certain events.

Trigger activator types:

* General Trigger

Basic trigger type used for most instances.

* -Enemies Dead Trigger

A trigger activator that, when all enemies it is a direct parent of are defeated, will activate a General Trigger activator.

## How to utilize
A general trigger contains 3 components to it:

![What it looks like in editor](https://i.imgur.com/gjVjoX2.png)

* Local

Ticking this on will disable any online syncing for this trigger. It will only activate for the player who triggered it.
* Host Only

Ticking this on will make the trigger only triggerable by the host of a netgame. Triggers the same in single player.

* Trigger Objects

These are reference objects that contain your "trigger receivers"

General triggers may also be triggered by the player touching their game object directly. It must be a trigger collider, and can have 3 different tags for different trigger requirements:
* Trigger

Triggers upon the player entering the objects collision

* TriggerStay

Triggers every fixed time step when the player stays inside of the objects collision

* TriggerExit

Triggers when the player exits the objects collision