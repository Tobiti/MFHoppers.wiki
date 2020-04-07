### Crops/Drop Settings

`pickupNamedItems` - Set whether to pick up items that are named

```
"cropHopper":
  type: crop
  pickupNamedItems: true
```

`crops / drops` - Set the crops or drops to pick up
```
"cropHopper":
  type: crop
  pickupNamedItems: true
  crops:
    - "CACTUS"
    - "SUGAR_CANE"
"mobHopper":
  type: mob
  pickupNamedItems: false
  crops:
    - "ROTTEN_FLESH"
    - "SLIME_BALL"
```

