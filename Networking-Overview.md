# Networking Overview

In Unity 5, the new networking standard is called the High Level API. However, some concepts we are trying to implement are extremely inefficient, difficult, or impossible with the HLAPI. Therefore, when it does not seem practical to use the HLAPI, we are using the Command/ClientRPC structure.

### Here's an example of how Command/ClientRPC networking works.
1. Player "ILoveMuffins" picks up a flashlight. Everybody else should be able to see the light, so it clearly needs to be a server object.

2. "ILoveMuffins" has a `TransportLayer` script in their Scene (every scene has exactly 1). We can use that to call a **Command** to attach a flashlight.

3. The **Command** is run on the server's instance of `TransportLayer`. This function will most likely call a **ClientRpc** function

4. The **ClientRpc** function runs on _every_ instance of `TransportLayer` (i.e., every player). There may be some logic in here to, for our example, attach the flashlight to the "correct" person.

### Well, hey, how do you find the "correct" player from a GameObject Array?
Say, for example, you have used `GameObject.FindGameObjectsWithTag("Player")`. You now have a `GameObject[]` which corresponds to all of the Player GameObjects in the scene. Every Player GameObject has a `NetworkIdentity` component attached, which has a `.netId` member. This can be used to distinguish the players, as that ID is Unity assigned and **is the same in every scene, client or host**.

---

## When should we use the HLAPI and when should we use the Command/ClientRPC structure?
There isn't a clear answer to this. The HLAPI is supposed to allow you to spawn objects "with client authority", but we had trouble with this early on, so we started using the Command/ClientRPC structure for spawning objects that "belong" to another player.

That said, we **are** using the HLAPI to spawn server-authoritative objects. Some examples of this include the Monster, and Pickups (e.g., batteries). The syntax for spawning server-authoritative objects using the HLAPI is: 

`GameObject spawnMe = (GameObject)Instantiate(aPrefab, new Vector3(0, 0, 0), new Quaternion());`
`NetworkServer.Spawn(spawnMe);`

But, as noted earlier, sometimes using the HLAPI method of spawning objects does not work for our purposes. The earliest example was attaching flashlights to players. When Player 1 turns on his flashlight, we want everyone to see the same effect. Using object instantiation and destruction did not make much sense for this, so we instead used Command/ClientRpc networking to turn on the light for that player in every scene.