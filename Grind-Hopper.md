### Mob Settings

`mob` - Set the default mob for the grind hopper<br>
`mob-blacklist` - Set the blacklisted mobs that won't be used 

```
    mob: PIG
    mob-blacklist:
      - "WITHER"
      - "ENDER_DRAGON"
```

***

### Damage Settings (Requires isAuto: true, explained below)

`damage` - How much damage to make
`stack_kill` - How much in the stack should it kill
`time` - The interval to kill

```
   damage: 0.5
   stack-kill: 0
   time: 10
```
`isAuto` - Set whether it should auto kill
`isGlobal` - Set to teleport any mob to the hopper

```
   isAuto: true
   isGlobal: false
```

***

### Convert Settings

**NOTE: THESE SETTINGS ARE OUTSIDE OF THE `hoppers:` SETTINGS!**

`title` - Set the title of the inventory<br>
`name` - Set the name of item placeholder (the mob)<br>
`lore` - Set the lore of the item placeholder (the mob)<br>
`default-price` - Set the default prices of the mobs<br>
`prices` - Set the override of prices for specific mobs<br>
`mob-blacklist` - Set which mobs should be blacklisted from the convert GUI<br>
`shouldLevelResetAfterConvert` - Set whether the hopper level should reset after being converted<br>
`allowConvertUpgradedHoppers` - Set whether upgraded hoppers can be converted


```
GrindConvert:
  convert-inventory:
    title: "&aChange your grinder mob!"
    item-placeholder:
      name: "&b%type%"
      lore:
        - "&7Change your grinder type to %type%"
        - "&b&l* &7Price: $%price%"
  default-price: 1000
  prices:
    - "COW:1500"
  mob-blacklist:
    - "GIANT"
    - "WITHER"
  shouldLevelResetAfterConvert: true
  allowConvertUpgradedHoppers: true
```
