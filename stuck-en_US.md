# Power: Stuck

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:stuck`

Providing Plugin: `RPGItems`

Default Trigger: `HIT`.  
All available Trigger: `ATTACHMENT`, `BOW_SHOOT`, `HIT`, `HIT_TAKEN`, `HURT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `RIGHT_CLICK`, `SNEAK`, `SPRINT`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Make target stuck
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* chance

  * Type: int
  * Default: 3

  Chance of triggering this power, 1/n

* conditions

  * Type: Set&lt;String&gt;

  Conditions of this power.

* cooldown

  * Type: int
  * Default: 0

  Cooldown of the power, in ticks.

* cost

  * Type: int
  * Default: 0

  Cost of this power (hit)

* costAoe

  * Type: int
  * Default: 0

  Cost of this power (right click)

* costPerEntity

  * Type: int
  * Default: 0

  Cost of this power (right click per entity)

* duration

  * Type: int
  * Default: 100

  Duration of this power in tick

* facing

  * Type: double
  * Default: 30.0

  Maximum effective view angle in degrees

* range

  * Type: int
  * Default: 10

  Range of AOE

* requireHurtByEntity

  * Type: boolean
  * Default: true

  Whether only run this power when hurt by entity.

* selectors

  * Type: Set&lt;String&gt;

  Selectors for this power.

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