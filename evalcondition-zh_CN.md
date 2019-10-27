# 技能：动态条件

<!-- 本文件是通过游戏内 `/rpgitem gen-wiki` 命令生成的。 -->
<!-- 请只在对应的 "beginCustomXXXX" 与 "endCustomXXXX" 间编辑。  -->
<!-- 如果您想修改技能或其属性的描述， -->
<!-- 请修改 "resources/lang/zh_CN.yml" 中对应的项。 -->

全名：`rpgitems:evalcondition`

来源插件：`RPGItems`

**标识技能**。

<!-- beginCustomHeader -->
<!-- endCustomHeader -->

## 说明

根据变量动态计算结果
<!-- beginCustomDescription -->
<!-- endCustomDescription -->

## 属性

* displayText

  * 类型：String

  技能的提示文字。

* expression

  * 类型：String

  计算条件结果的表达式

* id

  * 类型：String
  * **必填**

  此条件/选择器的ID。

* isCritical

  * 类型：boolean
  * 默认：false

  条件失败时是否中止当前触发。

* isStatic

  * 类型：boolean
  * 默认：false

  是否仅在触发开始时测试条件。

<!-- beginCustomProperties -->
<!-- endCustomProperties -->

## 示例

<!-- beginCustomExample -->
<!-- endCustomExample -->

## 说明

<!-- beginCustomNote -->
<!-- endCustomNote -->