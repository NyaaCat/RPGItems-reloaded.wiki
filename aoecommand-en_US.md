# Power: AOE Command

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:aoecommand`

Providing Plugin: `RPGItems`

Default Trigger: `RIGHT_CLICK`.  
All available Trigger: `ATTACHMENT`, `HIT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `RIGHT_CLICK`, `SNEAK`, `SPRINT`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Run command for entities in range. PowerSelector is applicable.
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* c

  * Type: int
  * Default: 100

  Maximum count of entities.

* command

  * Type: String
  * **Required**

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

* facing

  * Type: double
  * Default: 30.0

  Maximum effective view angle in degrees.

* mustsee

  * Type: boolean
  * Default: false

  Whether only apply to the entities within line of sight

* permission

  * Type: String

  Permission that will be given to user executing command

* r

  * Type: int
  * **Required**

  Maximum range in blocks.

* requireHurtByEntity

  * Type: boolean
  * Default: true

  Whether only run this power when hurt by entity.

* rm

  * Type: int
  * **Required**

  Minimum range in blocks.

* selectors

  * Type: Set&lt;String&gt;

  Selectors for this power.

* selfapplication

  * Type: boolean
  * Default: false

  Whether to apply command on triggering player.

* triggers

  * Type: Set&lt;Trigger&gt;
  * Default: RIGHT_CLICK

  Triggers of this power.

* type

  * Type: String
  * Default: entity

  Type of entities

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## Example

<!-- beginCustomExample -->
<!-- endCustomExample -->

## Note

<!-- beginCustomNote -->
<!-- endCustomNote -->