# How-To
To interact with the hakush.in API, use the `HakushinAPI` class.

```py
import hakushin

async with hakushin.HakushinAPI(hakushin.Game.HSR) as api:
    await api.fetch_characters()
async with hakushin.HakushinAPI(hakushin.Game.GI) as api:
    await api.fetch_weapon_detail(...)
async with hakushin.HakushinAPI(hakushin.Game.ZZZ) as api:
    await api.fetch_bangboos()
```