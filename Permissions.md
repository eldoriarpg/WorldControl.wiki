<!--ToC-->
* [General Permission Syntax](#general-permission-syntax)
* [Permission Groups](#permission-groups)
* [Modules](#modules)
  * [Bed Listener](#bed-listener)
  * [Join Listener](#join-listener)
  * [Bucket Listener](#bucket-listener)
  * [Craft Listener](#craft-listener)
  * [Enchant Listener](#enchant-listener)
  * [Drop Listener](#drop-listener)
  * [Pickup Listener](#pickup-listener)
  * [Interact Listener](#interact-listener)
  * [Entity Interact Listener](#entity-interact-listener)
  * [Throw Listener](#throw-listener)
  * [Use Listener](#use-listener)
  * [Place Listener](#place-listener)
  * [Break Listener](#break-listener)
  * [Breed Listener](#breed-listener)
  * [Damage Take By Entity Listener](#damage-take-by-entity-listener)
  * [Damage Deal By Entity Listener](#damage-deal-by-entity-listener)
  * [Damage Take Listener](#damage-take-listener)
  * [Ride Listener](#ride-listener)
  * [Tame Listener](#tame-listener)
  * [Target Listener](#target-listener)
  * [Hunger Listener](#hunger-listener)
  * [Smelt listener](#smelt-listener)
  * [Consume Listener](#consume-listener)
  * [Fish Listener](#fish-listener)
  * [Shear Listener](#shear-listener)
* [Commands](#commands)
  * [About](#about)
  * [Reload](#reload)
  * [Verbose](#verbose)
* [Permission List](#permission-list)
 
<!--/ToC-->

All permissions of World Control are located in the namespace `worldcontrol`. The namespace can be changed in the [config](Configuration).\
This site will always refer to the namespace `worldcontrol`

# General Permission Syntax
While reading the permission documentation you will encounter different placeholder names.\
These placeholders symbolize one value from a enum. Please make sure to use the correct name. The names are not caps sensitive.

MAT refers to the [Material Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).\
POTION refers to the [Potion Type Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html).\
CAUSE refers to the [Damage Cause Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html).\
ENTITY refers to the [Entity Type Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).\



These placeholders signalize that they allow you to use every enum value noted in the linked documentation.\
A permission with `worldcontrol.something.MAT|ENTITY` for example means that you can insert a Material or Entity type here.\
Please make sure that you use the correct version.\
The plugin will note down not values which can't be parsed on startup, but will not remove them.

# Permission Groups
You can group permissions together in permission groups.\
If a user has at least one group which contains the requests permission the action is allowed.\
A group can contain every value from the four mentioned enums above.\

To use a group permission add `group.<groupname>` to the permission instead of the enum value.

If you want to know how to create a permission group see the [config section](Configuration).

# Modules
The plugin is split into modules. Each module contains one or more listeners.\
You can enable and disable a module in the [config](Configuration).\
Only if a module is active the permission checks will be executed by the module.

## Bed Listener
The bed listener checks if a user is allowed to use a bed.

Permission:\
`worldcontrol.enterbed`

## Join Listener
Checks if a player can join.\
Will kick the player again of the player doesn't have the permission.\
Will suppress join and leave message.

**Enabling this without having the permission can lock you out of your server!**

Permission:\
`worldcontrol.join`

## Bucket Listener
Checks if a player is allowed to fill or empty a bucket with stuff.\

Permission:\
`worldcontrol.bucket.fill.MAT|ENTITY`\
`worldcontrol.bucket.empty.MAT|ENTITY`

## Craft Listener
Checks if a player is allowed to craft a item.\

Permission:\
`worldcontrol.craft.MAT`

## Enchant Listener
Checks if a player is allowed to enchant a item.\

Permission:\
`worldcontrol.enchant.MAT`

## Drop Listener
Checks if a player is allowed to drop a item.\

Permission:\
`worldcontrol.drop.MAT` <- Will be checked for all players
`worldcontrol.creativedrop.MAT` <- Will be checked for creative players additionally. To drop a item in creative a player need the permission for drop and creativedrop.

## Pickup Listener
Checks if a player is allowed to pick up a item.\

Permission:\
`worldcontrol.pickup.MAT`

## Interact Listener
Checks if a player can interact with a material.\

Permission:\
`worldcontrol.interact.MAT`

## Entity Interact Listener
Checks if a player can interact with a entity.\

Permission:\
`worldcontrol.interact.ENTITY`

## Throw Listener
Checks if a player can throw a material.\

Permission:\
`worldcontrol.throw.MAT` <- use for general throwable items.\
`worldcontrol.throw.potion.splash.POTION` <- Use for splash potion.\
`worldcontrol.throw.potion.lingering.POTION` -> Use for lingering potion.

## Use Listener
Checks if a player can use a item.

Permission:\
`worldcontrol.use.MAT`

## Place Listener
Checks if a player can place a block.

Permission:\
`worldcontrol.place.MAT`

## Break Listener
Checks if a player can break a block.

Permission:\
`worldcontrol.break.MAT` <- Permission to break a block. Drop replacements will be dropped if available.
`worldcontrol.breakandreceive.MAT` -> Permission to break a block and receive drops.

## Breed Listener
Checks if a player can breed this entity.

Permission:\
`worldcontrol.breed.ENTITY`

## Damage Take By Entity Listener
Checks if a player can take damage from an entity.

Permission:\
`worldcontrol.takeDamage.ENTITY|MAT` <- The plugin detects the sender of a entity. When a player receives damage from a arrow which was dropped by an dispenser the source will be the dispenser. In this case a material is possible.

## Damage Deal By Entity Listener
Checks if a player can deal damage to an entity.

Permission:\
`worldcontrol.damageDeal.ENTITY`

## Damage Take Listener
Checks if a player can receive damage through a cause.

Permission:\
`worldcontrol.receivedamage.CAUSE`

## Ride Listener
Checks if a player can ride an entity.

Permission:\
`worldcontrol.ride.ENTITY`

## Tame Listener
Checks if a player can tame an entity.

Permission:\
`worldcontrol.tame.ENTITY`

## Target Listener
Checks if a player can be the target of an entity.

Permission:\
`worldcontrol.target.ENTITY`

## Hunger Listener
Checks if a player can become hungry.

Permission:\
`worldcontrol.receivehunger`

## Smelt listener
Checks if a player can smelt an item.\
This has limited usage and wont block that a player fills items with a hopper in a furnace.

Permission:\
`worldcontrol.smelt.MAT`

## Consume Listener
Checks if a player can consume an item.

Permission:\
`worldcontrol.consume.MAT`

## Fish Listener
Checks if a player can fish an item.

Permission:\
`worldcontrol.fish.MAT`

## Shear Listener
Checks if a player can shear an entity.

Permission:\
`worldcontrol.shear.ENTITY`

# Commands
World Control provides only three commands currently.\
These command permissions are all and always located in the `worldcontrol` permission space.

## About
Some Information about the plugin.

## Reload
Reload the config from disk.

Permission:\
`worldcontrol.command.reload`

## Verbose
Verbose logging for permission checks.

Parameter: `wc verbose [on|off] [player]`

Permission:\
`worldcontrol.command.verbose`

# Permission List
This is a general list of permissions. If you want to have the meaning of it look in the upper section.

- `worldcontrol.enterbed`
- `worldcontrol.join`
- `worldcontrol.bucket.fill.MAT|ENTITY`
- `worldcontrol.bucket.empty.MAT|ENTITY`
- `worldcontrol.craft.MAT`
- `worldcontrol.enchant.MAT`
- `worldcontrol.drop.MAT`
- `worldcontrol.creativedrop.MAT`
- `worldcontrol.pickup.MAT`
- `worldcontrol.interact.MAT`
- `worldcontrol.interact.ENTITY`
- `worldcontrol.throw.MAT`
- `worldcontrol.throw.potion.splash.POTION`
- `worldcontrol.throw.potion.lingering.POTION`
- `worldcontrol.use.MAT`
- `worldcontrol.place.MAT`
- `worldcontrol.break.MAT`
- `worldcontrol.breakandreceive.MAT`
- `worldcontrol.breed.ENTITY`
- `worldcontrol.takeDamage.ENTITY|MAT`
- `worldcontrol.damageDeal.ENTITY`
- `worldcontrol.receivedamage.CAUSE`
- `worldcontrol.ride.ENTITY`
- `worldcontrol.tame.ENTITY`
- `worldcontrol.target.ENTITY`
- `worldcontrol.receivehunger`
- `worldcontrol.smelt.MAT`
- `worldcontrol.consume.MAT`
- `worldcontrol.fish.MAT`
- `worldcontrol.shear.ENTITY`
