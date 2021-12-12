This page will tell you how you would request a single Player from the API through their Case Sensitive Username.

```python
import asyncio #Mainly to run the request, you don't need this if the parent function is async.
from mcStalker.mcStalker import Player #Normal
from mcStalker.cachedMCStalker import Player #Cached
```
Once you import the classes, you need to initialise them with your [API Key](https://mcstalker.com/register).

```python
Player = Player("Your API Key")
```
Now that we've instantiated the class with our API Key, we can use all its functions. To return a Player._Player object, or to essentially conduct a player lookup, we need to use the `Player.returnPlayer(username)` function.

```python
TheOnlyWayUp = asyncio.run(Player.returnPlayer("TheOnlyWayUp"))
```

If we check the type of `TheOnlyWayUp`, we'll get `Player._Player`. This object has a few attributes that'll give you some more information about them.

```python
>>> TheOnlyWayUp.name #The Username of the Player
'TheOnlyWayUp'

>>> TheOnlyWayUp.uuid #The Player's UUID
'a4e08607a92441aa83513c6d72f8a3a7'

>>> TheOnlyWayUp.addedAt #When the player was first added to the database
1637133455

>>> TheOnlyWayUp.lastSeen #The last time the player was seen online
1638695896

>>> TheOnlyWayUp.servers #All the servers they were seen on
[mcStalker.Server._Server, mcStalker.Server._Server, ...]

>>> TheOnlyWayUp.raw #The raw, cleaned json response from the server.
{}
```

That's all for the Player class, as the API is updated, so will the library and the docs.