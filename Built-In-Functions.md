Built-In Functions

## Example
```json
"effects": [
  {
    "type": "spawn_entity",
    "entity_type": "minecraft:evoker",
    "count": {
      "type": "divide",
      "first": {
        "type": "world",
        "value": "time"
      },
      "second": {
        "type": "constant",
        "value": 1000
      }
    }
  }
]
```
The above use of the function system divides the current world time by 1000 and returns it to the effect, causing (time/1000) evokers to spawn.