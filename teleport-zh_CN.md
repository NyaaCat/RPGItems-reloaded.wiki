# 技能：传送

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:teleport`

来源插件：`RPGItems`

默认触发：`PROJECTILE_HIT`, `RIGHT_CLICK`。  
可用触发：`ATTACHMENT`, `BOW_SHOOT`, `LEFT_CLICK`, `OFFHAND_CLICK`, `PROJECTILE_HIT`, `RIGHT_CLICK`, `SNEAK`, `SPRINT`。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

传送到视线方向或者弹射物击中位置
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* conditions

  * 类型：Set&lt;String&gt;

  技能的条件。

* cooldown

  * 类型：int
  * 默认：0

  技能的冷却时间，以游戏刻为单位。

* cost

  * 类型：int
  * 默认：0

  技能的耐久消耗量。

* distance

  * 类型：int
  * 默认：5

  最大距离

* targetMode

  * 类型：Teleport$TargetMode
  * 默认：DEFAULT

  寻找传送点的模式

* triggers

  * 类型：Set&lt;Trigger&gt;
  * 默认：PROJECTILE_HIT,RIGHT_CLICK

  技能的触发。

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->