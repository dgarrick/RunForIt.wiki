# Scripts Documentation
## CollisionDetection
The general purpose of this script is to be the handler for all RigidBody collisions. The script is to be attached to collidables that need to "do something" upon collision. **We want collision computation to be server-authoritative.**

### Methods

`void OnCollisionEnter(Collision other)`

General handler for collisions. Since this script is attached to objects and not players, we are particularly interested in the interactions where `other` is a Player object. From there, we can call the correct Command function to make the server do whatever the intended interaction is.

**NOTE:** The code in this function should be wrapped in a `isServer` conditional. This script is attached to collidable objects, and we want the collision detection (and what follows after detection) to be server-authoritative.

---

## FlashLightScript
Handles flashlight logic and mathematics. Should be attached to active (player-held) flashlight objects.

### Methods
`public void changeStatus(int status)`

turns the flashlight Off (0), On (1), or Super-On (2). It flips the internal booleans `isOn` and `isBright` accordingly.

`void checkCharge()`

This method is invoked as repeating. It determines how bright and how much charge should be in the "batteries" after each invocation.

`public void increaseCharge(float n)`

Adds `n` to the internal `charge` value. Used if you pick up a battery.

---

## HeadBob

Standard Assets script. Makes the camera simulate a "bobbing effect".

---

## MonsterAI

Houses logic for where and how the monster should act. Should only be attached to the Monster Game Object.

### Methods

`void updateTargetTransform()`

Sets the exact coordinates of where the monster should be going.

`void considerNewTargets()`

**At the time of writing**, looks to see if a different target has become closer. In general, this should be used to consider if there is a "more opportunistic" player for the monster to hunt down.

---

## MouseLook

Standard Assets script for making the mouse control the camera.

---

## ObjectSpawner

Houses the spawning of _server-authoritative_ network objects, such as the Monster, and pickups. Exists only on the server.

### Methods

`void loadResources()`

Loads prefab resources into scope.

`void checkForNewPlayers()`

Scrapes for new Player GameObjects in the scene and calls `spawnEssentialsNear` if a new one is found.

`void spawnEssentialsNear(GameObject player)`

Handles spawning "starting items" somewhere in the players vicinity.

`void initialSpawns()`

Handles the spawning of objects that should exist when the game first starts, such as the Monster.

`void spawnBattery()`

Spawns a battery at a random location when invoked.

---

## RigidbodyFirstPersonController

Unity Standard Assets script that is **THE** Player Prefab script. So far, we've only put some hacks in some constructors and used it to determine if you are "dead".

---

## TransportLayer

Houses the functions that work under the `[Command]` and `[ClientRpc]` system. Mostly used for spawning player-authoritative objects, such as a held flashlight. This should probably get its own page.
