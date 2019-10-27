# Power: Potion Tick

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:potiontick`

Providing Plugin: `RPGItems`

Default Trigger: `TICK`.  
All available Trigger: `SNEAKING`, `TICK`, `TICK_OFFHAND`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Apply effect to player when equipped
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* amplifier

  * Type: int
  * **Required**

  Amplifier of potion effect

* clear

  * Type: boolean
  * Default: false

  Whether to remove the effect instead of adding it

* conditions

  * Type: Set&lt;String&gt;

  Conditions of this power.

* cost

  * Type: int
  * Default: 0

  Durability cost of the power.

* duration

  * Type: int
  * Default: 60

  Time of potion effect, in ticks

* effect

  * Type: PotionEffectType
  * Default: SPEED

  Type of potion effect

* interval

  * Type: int
  * Default: 0

  Interval of this power

* triggers

  * Type: Set&lt;Trigger&gt;
  * Default: TICK

  Triggers of this power.

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## Example

<!-- beginCustomExample -->
<!-- endCustomExample -->

## Note

<!-- beginCustomNote -->
<!-- endCustomNote -->