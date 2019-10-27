# Power: Potion Hit

<!-- This file is generated ingame by `/rpgitem gen-wiki`. -->
<!-- Please only edit between "beginCustomXXXX" and "endCustomXXXX".  -->
<!-- If you want to edit description of this power or property, -->
<!-- please edit corresponding section in "resources/lang/en_US.yml" -->

Full Name: `rpgitems:potionhit`

Providing Plugin: `RPGItems`

Trigger: `HIT`, `LIVINGENTITY`.

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## Description

Apply effect to enemy when hit
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## Properties

* amplifier

  * Type: int
  * **Required**

  Amplifier of potion effect

* chance

  * Type: int
  * Default: 20

  Chance of triggering this power, 1/n

* conditions

  * Type: Set&lt;String&gt;

  Conditions of this power.

* cost

  * Type: int
  * Default: 0

  Durability cost of the power.

* duration

  * Type: int
  * **Required**

  Duration of potion effect, in ticks

* type

  * Type: PotionEffectType
  * Default: HARM

  Type of potion effect

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## Example

<!-- beginCustomExample -->
<!-- endCustomExample -->

## Note

<!-- beginCustomNote -->
<!-- endCustomNote -->