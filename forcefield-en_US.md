# Power: Force Field

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:forcefield`

Providing Plugin: `RPGItems`

Default Trigger: `RIGHT_CLICK`.  
All available Trigger: `ATTACHMENT`, `HIT_TAKEN`, `HURT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `RIGHT_CLICK`, `SNEAK`, `SPRINT`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Creates a force field around the player
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* base

  * Type: int
  * **Required**

  Base of force field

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

* height

  * Type: int
  * **Required**

  Height of force field

* radius

  * Type: int
  * **Required**

  Radius of force field

* requireHurtByEntity

  * Type: boolean
  * Default: true

  Whether only run this power when hurt by entity.

* triggers

  * Type: Set&lt;Trigger&gt;
  * Default: RIGHT_CLICK

  Triggers of this power.

* ttl

  * Type: int
  * Default: 100

  Time to live

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## Example

<!-- beginCustomExample -->
<!-- endCustomExample -->

## Note

<!-- beginCustomNote -->
<!-- endCustomNote -->