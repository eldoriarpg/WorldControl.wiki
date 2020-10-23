<!--ToC-->
* [Config](#config)
  * [General](#general)
  * [Modules](#modules)
  * [Drop Replacements](#drop-replacements)
  * [Permission groups](#permission-groups)
* [Example config](#example-config)
 
<!--/ToC-->
Welcome to the configuration of World Control.

# Config
**version**\
The config contains a `version` key.\
Changing this key can result in a config wipe or other unintended behavior.

## General
**debug** `default: false`\
Valid Values: `true`, `false`\
You like spam and a lot of prints on your console? Set this to true. Otherwise you wont need it...

**language** `default: en_US`\
Valid values: `en_US`, `de_DE`, `any own language file`\
This will change the language of the plugin. If you want you, can create your own language file in the messages directory.\
Please use a valid language code consisting of two characters `xx` or four `xx_xx`. If your language file misses some keys the plugin will use the fallback language `en_US`

**permissionSpace** `default: worldcontrol`\
This is the permission space for the world control action permissions.\
This can be used for basic backwards compatibility with modifyworld. However this will not replace a proper check of your permissions. World Control has a lot of different permissions.\
This will not change the permissions required for commands.

## Modules
This section is the core of World Control.\
Each module can be found here. They will be filled by default.\

**clazz**\
The name of the module\
Don't touch this...

**enabled** `default: false`\
Valid Values: `true`, `false`\
This is the state of the module.\
**All modules are disabled on config creation**

**errorMessageEnabled** `default: true`\
Valid Values: `true`, `false`\
Setting this to true will enable messages for the user when the user lacks permission for an action.\
Some Modules have set this to false per default to avoid spam.

## Drop Replacements
Drop replacement are a list of replacements to add a replacement copy the section below:
```yaml
    - ==: ewcDropReplacement
      material: MAT
      replacement: MAT
      amount: 1
```
This will add a replacement. remove the `[]` from the `replacements` key.
A command for this will come in the future.

**material**\
Valid Values: [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)\
Define the material which should be replaced.

**replacement**\
Valid Values: [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)\
Define the material which should be dropped instead.

**amount**\
Valid values: `1-64`\
Define how many of the replacements should be dropped.

## Permission groups
[Permission groups](Permissions#permission-groups) allow you to define an alias for a group of [enum values](Permissions#general-permission-syntax).\
To add a group add the following:
```yaml
    - ==: ewcPermissionGroup
      name: 'example'
      entries:
        - entry
        - another_entry
```

**name**\
Name of the group. will be used as `group.name` in the permissions.

**entries**\
List of [enum values](Permissions#general-permission-syntax) which are part of the group

# Example config
This is a example config.\
This config can, but should not be used. Use it as a orientation when creating new permission groups or drop replacements.

```yaml
version: 1
general:
  ==: ewcGeneral
  debug: false
  language: en_US
  permissionSpace: worldcontrol
modules:
  ==: ewcModules
  moduleSettings:
    - ==: ewcModuleSetting
      clazz: PickupListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: BucketListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: PlaceListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: BreakListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: TargetListener
      enabled: false
      errorMessageEnabled: false
    - ==: ewcModuleSetting
      clazz: DamageTakeByEntityListener
      enabled: false
      errorMessageEnabled: false
    - ==: ewcModuleSetting
      clazz: DamageDealByEntityListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: DamageTakeListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: TameListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: ShearListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: MaterialInteractListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: RideListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: HungerListener
      enabled: false
      errorMessageEnabled: false
    - ==: ewcModuleSetting
      clazz: LoginListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: EnchantListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: EntityInteractListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: DropListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: CraftListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: EntityLootListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: BedListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: SmeltListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: ThrowListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: ConsumeListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: FishListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: BreedListener
      enabled: false
      errorMessageEnabled: true
    - ==: ewcModuleSetting
      clazz: UseListener
      enabled: false
      errorMessageEnabled: true
dropReplacements:
  ==: ewcDropReplacements
  replacements:
    - ==: ewcDropReplacement
      material: stone
      replacement: cobblestone
      amount: 1
    - ==: ewcDropReplacement
      material: diamond_ore
      replacement: coal
      amount: 6
permissionGroups:
  ==: ewcPermissionGroups
  permissionGroups:
    - ==: ewcPermissionGroup
      name: 'example'
      entries:
        - stone
        - cobblestone
    - ==: ewcPermissionGroup
      name: 'anotherExample'
      entries:
        - diamond
        - diamond_ore
```