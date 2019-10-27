# 技能：计分板

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:scoreboard`

来源插件：`RPGItems`

默认触发：`RIGHT_CLICK`。  
可用触发：`ATTACHMENT`, `BOW_SHOOT`, `HIT`, `HIT_TAKEN`, `HURT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `PICKUP_OFF_HAND`, `PLACE_OFF_HAND`, `PROJECTILE_HIT`, `RIGHT_CLICK`, `SNEAK`, `SNEAKING`, `SPRINT`, `SWAP_TO_MAINHAND`, `SWAP_TO_OFFHAND`, `TICK`, `TICK_OFFHAND`。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

添加或移除玩家的计分板标签或队伍
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* cost

  * 类型：int
  * 默认：0

  技能的耐久消耗量。

* scoreOperation

  * 类型：Scoreboard$ScoreboardOperation
  * 默认：NO_OP

  MISSING_LANG<message.power.no_description>

* team

  * 类型：String

  需要加入或离开的队伍，`JOIN,!LEAVE`

* triggers

  * 类型：Set&lt;Trigger&gt;
  * 默认：RIGHT_CLICK

  技能的触发。

* objective

  * 类型：String

  MISSING_LANG<message.power.no_description>

* abortOnSuccess

  * 类型：boolean
  * 默认：false

  成功后中止后续技能

* requireHurtByEntity

  * 类型：boolean
  * 默认：true

  MISSING_LANG<message.power.no_description>

* delay

  * 类型：long
  * 默认：20

  MISSING_LANG<message.power.no_description>

* cooldown

  * 类型：int
  * 默认：0

  技能的冷却时间，以游戏刻为单位。

* tag

  * 类型：String

  需要添加或移除的标签，`TO_ADD,!TO_REMOVE`

* conditions

  * 类型：Set&lt;String&gt;

  技能的条件。

* reverseTagAfterDelay

  * 类型：boolean
  * 默认：false

  MISSING_LANG<message.power.no_description>

* value

  * 类型：int
  * 默认：0

  MISSING_LANG<message.power.no_description>

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->