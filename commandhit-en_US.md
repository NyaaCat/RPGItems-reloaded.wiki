# Power: Command Hit

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:commandhit`

Providing Plugin: `RPGItems`

Default Trigger: `HIT`.  
All available Trigger: `HIT`, `LIVINGENTITY`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Run a command when hits someting.
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* command

  * Type: String

  Command to be executed

* conditions

  * Type: Set&lt;String&gt;

  Conditions of this power.

* cooldown

  * Type: int
  * **Required**

  Cooldown of the power, in ticks.

* cost

  * Type: int
  * Default: 0

  Durability cost of the power.

* display

  * Type: String
  * **Required**

  Display text of this power.

* minDamage

  * Type: double
  * Default: 0.0

  Minimum damage to trigger

* permission

  * Type: String

  Permission that will be given to user executing command

* requireHurtByEntity

  * Type: boolean
  * Default: true

  Whether only run this power when hurt by entity.

* triggers

  * Type: Set&lt;Trigger&gt;
  * Default: HIT

  Triggers of this power.

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## Example

<!-- beginCustomExample -->
<!-- endCustomExample -->

## Note

<!-- beginCustomNote -->
<!-- endCustomNote -->