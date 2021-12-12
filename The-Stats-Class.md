This page will tell you how to retrieve API Statistics, like how many servers & players are in the database.

```python
import asyncio #Mainly to run the request, you don't need this if the parent function is async.
from mcStalker.mcStalker import Stats #Normal
from mcStalker.cachedMCStalker import Stats #Cached
```
Once you import the classes, you need to initialise them with your [API Key](https://mcstalker.com/register).

```python
Stats = Stats("Your API Key")
```
Now that we've instantiated the class with our API Key, we can use all its functions. To return a Stats._Stats object, or to essentially retrieve statistics, we need to use the `Stats.returnStats()` function.

```python
stats = asyncio.run(Stats.returnStats())
```

If we check the type of `stats`, we'll get `Stats._Stats`. This object has a few attributes that'll give you some more information about them.

```python
>>> stats.updated #When the stats were last updated
1639318731

>>> stats.players #The number of players in the database
153800

>>> stats.servers #The number of servers in the database
323606
```

That's it for the Stats class, and that marks the end of the docs, if you face any errors that you can't resolve through google, join our [Discord](https://discord.gg/bQhzbg27cm) and ping TheOnlyWayUp#1231. If you feel like it's an issue with the repository itself and not a mistake on your part, make an issue [here](https://github.com/TheOnlyWayUp/mcStalkerApiWrapper/issues). Happy coding :)