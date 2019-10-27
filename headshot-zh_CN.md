# 技能：爆头

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:headshot`

来源插件：`RPGItems`

触发：`HIT`。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

弹射物爆头时增加伤害
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* conditions

  * 类型：Set&lt;String&gt;

  技能的条件。

* cost

  * 类型：int
  * 默认：0

  技能的耐久消耗量。

* factor

  * 类型：double
  * 默认：1.5

  伤害倍率。造成 factor * damage 伤害

* particleEnemy

  * 类型：boolean
  * 默认：true

  是否显示被爆头粒子效果

* setBaseDamage

  * 类型：boolean
  * 默认：false

  是否设为基础伤害（伤害增益可叠加）

* soundEnemy

  * 类型：boolean
  * 默认：false

  是否显示被爆头粒子音效

* soundSelf

  * 类型：boolean
  * 默认：true

  是否显示爆头粒子音效

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->