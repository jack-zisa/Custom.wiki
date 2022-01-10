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