[Home](https://github.com/creoii/Custom/wiki)

Villager trades are offered by Villagers, who will buy one or two items in return for another.

## Example
```json
{
  "identifier": "custom:test",
  "profession": "farmer",
  "trade_level": 1,
  "sell_count": 64,
  "sell_item": "minecraft:emerald",
  "first_price": 1,
  "first_buy_item": "minecraft:diamond"
}
```

## Key
**identifier:** used internally to define the trade.

**profession:** the villager profession that will offer the trade.

**trade_level:** the profession level at which the trade is found.

**sell_count:** number of items to be sold.

**sell_item:** the internal name of the item to be sold.

**first_price:** number of items required for the first buy item.

**first_buy_item:** the internal name of the first buy item.

**second_price:** number of items required for the second buy item.

**second_buy_item:** the internal name of the second buy item.