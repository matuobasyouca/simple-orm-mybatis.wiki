simple-orm-mybatis 期望的就是提供一个开箱即用的mybatis封装层，对于原始代码无任何改动，配合spring直接注入即可使用。

整个项目中唯一的入口就是 **BaseDao** 这个类，只要在自己的项目注入之后，就可以无需mapper或者xml直接操作数据库。
针对BaseDao主要分为增删改查四类方法。

注意点：
1. 当实体中存在数据库中没有的字段时，可以在属性上添加 **@NotDatabaseField** 注解标记无需映射数据库