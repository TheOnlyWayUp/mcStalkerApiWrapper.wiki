Thanks for using the MCStalker API Wrapper, leaving a star would mean a ton :)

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