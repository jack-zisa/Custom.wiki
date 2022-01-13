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
The above use of the function system divides the current world time by 1000 and returns it to the effect, resulting in (time/1000) evokers spawning.

## Functions
 * **add**: takes two arguments, adding the first and the second.
 * **subtract**: takes two arguments, subtracting the second from the first.
 * **multiply**: takes two arguments, multiplying the first by the second.
 * **divide**: takes two arguments, dividing the first by the second.


 * **abs**: takes one argument, returning its absolute value.
 * **sqrt**: takes one argument, returning its square root.