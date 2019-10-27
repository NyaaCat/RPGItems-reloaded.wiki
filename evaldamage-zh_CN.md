# 技能：动态伤害

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:evaldamage`

来源插件：`RPGItems`

默认触发：`HIT`。  
可用触发：`HIT`, `HIT_TAKEN`。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

根据变量动态计算伤害
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* setBaseDamage

  * 类型：boolean
  * 默认：false

  是否设为基础伤害（伤害增益可叠加）

* expression

  * 类型：String

  计算伤害的表达式

* display

  * 类型：String

  显示名称

* conditions

  * 类型：Set&lt;String&gt;

  技能的条件。

* triggers

  * 类型：Set&lt;Trigger&gt;
  * 默认：HIT

  技能的触发。

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->