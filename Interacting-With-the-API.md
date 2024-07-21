# How-To
To interact with the hakush.in API, use the `HakushinAPI` class.

```py
import hakushin

async with hakushin.HakushinAPI() as api:
    await api.fetch_characters(hakushin.Game.HSR)
```

You can find all methods that the client has in [hakushin/client.py](https://github.com/seriaati/hakushin-py/blob/main/hakushin/client.py)