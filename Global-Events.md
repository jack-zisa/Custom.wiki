[Home](https://github.com/creoii/Custom/wiki)

Global events are run every world tick (20 times/second).

## Example
```json
{
  "identifier": "custom:test",
  "type": "server_world_tick",
  "conditions": [
    {
      "type": "random_chance",
      "chance": 0.025
    }
  ],
  "effects": [
    {
      "type": "send_message",
      "text": "TEST GLOBAL EVENT",
      "formatting": [
        "red",
        "obfuscated"
      ],
      "action_bar": false
    }
  ]
}
```

## Types
**client_world_tick:** runs every client world tick

**server_world_tick:** runs every server world tick