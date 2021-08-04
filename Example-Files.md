Kill 10 Zubats, for category "battle", resets every hour

```
{
  "questType": "REPEATABLE",
  "frequency": {
    "seconds": 3600,
    "nanos": 0
  },
  "id": "killzubat",
  "title": "\u0026d\u0026lZubat Hunter",
  "categoryId": "battle",
  "position": 9,
  "task": {
    "taskType": "DEFEAT_POKEMON",
    "species": "Zubat",
    "any": false,
    "title": "\u0026d\u0026lZubat Hunter",
    "totalAmount": 10
  },
  "rewards": [
    {
      "rewardType": "COMMAND",
      "name": "10 Coins",
      "command": "eco add %player% 10"
    }
  ],
  "lore": [
    "\u0026e\u0026lKill 10 Zubats"
  ],
  "icon": "minecraft:web",
  "requirePermission": false
}
```

Catch any 10 pokemon, only 1 time
```
{
  "questType": "ONE_TIME",
  "id": "catch1",
  "title": "Catching1",
  "categoryId": "catching",
  "position": 0,
  "task": {
    "taskType": "CATCH_POKEMON",
    "species": "Pikachu",
    "any": true,
    "title": "Catching1",
    "totalAmount": 10
  },
  "rewards": [],
  "lore": [],
  "icon": "minecraft:paper",
  "requirePermission": false
}
```