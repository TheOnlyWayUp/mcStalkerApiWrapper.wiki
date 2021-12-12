Thanks for using the MCStalker API Wrapper, leaving a star would mean a ton :)

Discord - https://discord.gg/bQhzbg27cm

Create an Issue - https://github.com/TheOnlyWayUp/mcStalkerApiWrapper/issues

**NOTE** - If it any time you're coding and are a bit confused with something regarding the library, you can do -
```python
from mcStalker.mcStalker import Help
Help()
```
This'll give you a shortened version with some examples and such, and if you want more information about a particular class or function, you can do help(function/class), all classes and functions in the wrapper are well documented within the code itself.

---------------

Imports - 

Normal
```python
from mcStalker.mcStalker import Player
from mcStalker.mcStalker import Server
from mcStalker.mcStalker import Stats
```

Cached
```python
from mcStalker.cachedMCStalker import Player
from mcStalker.cachedMCStalker import Server
from mcStalker.cachedMCStalker import Stats
```

The usage for both imports are the same, you don't need to change your code if you want to switch, cached simply means that, every time you make a request, if you call the same function, with the same parameters again, it'll give you the same response instead of checking the API (cache lasts 5 minutes, and for 1024 requests). Essentially, if you want to save your Monthly Requests or such, this is what you should be using.

**NOTE** - This Feature isn't mentioned anywhere else in the Wiki, to choose how long the cache lasts, while initialising, you can set the cacheTime to the number of seconds you want.
```python
from mcStalker.cachedMCStalker import Player
from mcStalker.cachedMCStalker import Server
from mcStalker.cachedMCStalker import Stats

Player = Player(key, 300) #300 is optional, and refers to the cacheTime arg.
Server = Server(key, cacheTime=300) #Does the same thing
Stats = Stats(key) #This also works as the default time is set to 300 seconds.
```