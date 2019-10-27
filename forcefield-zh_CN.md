# 技能：力场护盾

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:forcefield`

来源插件：`RPGItems`

默认触发：`RIGHT_CLICK`。  
可用触发：`ATTACHMENT`, `HIT_TAKEN`, `HURT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `RIGHT_CLICK`, `SNEAK`, `SPRINT`。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

在玩家周围用屏障生成一个力场护盾
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* base

  * 类型：int
  * **必填**

  护盾的地基

* conditions

  * 类型：Set&lt;String&gt;

  技能的条件。

* cooldown

  * 类型：int
  * **必填**

  技能的冷却时间，以游戏刻为单位。

* cost

  * 类型：int
  * 默认：0

  技能的耐久消耗量。

* height

  * 类型：int
  * **必填**

  护盾的高度

* radius

  * 类型：int
  * **必填**

  护盾的半径

* requireHurtByEntity

  * 类型：boolean
  * 默认：true

  MISSING_LANG<message.power.no_description>

* triggers

  * 类型：Set&lt;Trigger&gt;
  * 默认：RIGHT_CLICK

  技能的触发。

* ttl

  * 类型：int
  * 默认：100

  护盾的持续时间

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->