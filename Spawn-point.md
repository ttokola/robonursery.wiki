TODO: Add referred script

Spawn point script can be attached to empty GameObjet to create spawning point.

In spawn point configuration there is possible to define spawn radius and spawn area checking radius.

Calling spawn point script returns non-occupied spawn location and if there is no good location to spawn, it returns infinity negative Vector3

´´´csharp
Vector3 spawnPos = GameObject.Find("Spawn_Livingroom").GetComponent<GetSpawnPoint>().getSpawnPoint();
´´´