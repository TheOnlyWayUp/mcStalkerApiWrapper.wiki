**The returnTopServers page is slightly outdated, a few new attributes have been added such as whitelist and auth status. Everything has docstrings inside the code, you can import the function and call help(function) to view its functions and parameters. Please do this to receive the most up to date information on functions and attributes.**

This page will tell you how you would request a single Player from the API through their Case Sensitive Username.

```python
import asyncio #Mainly to run the request, you don't need this if the parent function is async.
from mcStalker.mcStalker import Server #Normal
from mcStalker.cachedMCStalker import Server #Cached
```
Once you import the classes, you need to initialise them with your [API Key](https://mcstalker.com/register).

```python
Server = Server("Your API Key")
```

Now that we've instantiated the class with our API Key, we can use all its functions. To return a Player._Server object, or to essentially conduct a server lookup, we need to use the `Server.returnServer(ip)` function.

```python
server = asyncio.run(Server.returnServer("51.38.142.222"))
```

If we check the type of `server`, we'll get `Server._Server`. This object has a few attributes that'll give you some more information about them.

```python
>>> server.ip #The IP Address of the Server
'51.38.142.222'

>>> server.favicon #The Base64 Encoded Favicon of the server
'base64 image'

>>> server.hostname #The hostname of the server, or the 'normal' IP.
'ip222.ip-51-38-142.eu'

>>> server.players #A Historical list of all players seen on the server
[Player._Player, Player._Player, ...]

>>> server.slots #The slots of the server, like online:3, max:35
{"online": 24, "max": 25}

>>> server.motd #The Server's MOTD
"MEGADROP 1.16.5"

>>> server.added #When the server was first added to the database
1637133455

>>> server.lastPinged #When the server was last pinged
1638695896

>>> server.vanilla #Whether the server is Vanilla or not
False

>>> server.ipInfo #The Server's IP Information.
<Server._ipInfo Object>

>>> server.version #The server's Version.
'1.17.1'

>>> server.raw #The raw, cleaned json response from the server.
{}
```

That's the Server.returnServer function, but there's one more function that this class has, and that's returnTopServers.

```python
topServers = asyncio.run(Server.returnTopServers(

version: int = 756, #The protocol number of the version the servers need to be
sort: str = "updated", #Whether to sort by Empty, Updated, etc
ascending: bool = False, #Whether or not the responses should be in Ascending or Descending order.
peopleOnline: bool = True, #If people have to be online on the server
country: str = "all", #The country (code) of a server for it to be added.
vanilla: bool = False, #Whether or not the server has to be vanilla
motd: str = "", #The motd of the server
page: int = 1, #The page of the lookup, each page contains 64 servers.

))
```

Now that we've requested the server, let's look at its output.

```python
>>> print(topServers)
[Server._Server, Server._Server, ...]

>>> print(len(topServers)) #Will always be 64 or lower.
64
```

The returnTopServers function will always return a list of length 64 or lower, containing Server._Server objects, which have been explained in detail above.

Before I end this page, I'd also like to explain the Server._ipInfo object. The Server._Server.ipInfo returns a Server._ipInfo object, which has it's own attributes.

```python
ipInfo = Server.ipInfo
```

I'm using the same Server as the one in the first example, now let's look at ipInfo's attributes.

```python
>>> ipInfo.loc #The Longitude and Latitude
'52.2298,21.0118'

>>> ipInfo.org #The company that owns it
'AS16276 OVH SAS'

>>> ipInfo.city #The city the server is in
'Warsaw'

>>> ipInfo.postal #The postal code of the region the server is in
'00-002'

>>> ipInfo.region #The region the server is in
'Mazovia'

>>> ipInfo.hostname #The same as Server._Server.hostname
'ip222.ip-51-38-142.eu'

>>> ipInfo.timezone #The timezone of the server
'Europe/Warsaw'
```

That's all for the Server class.