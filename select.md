### 查询（Select）
查询方法全部以*select*开头，一共有五个方法，所有方法都只实现了列表的查询，没有特意去实现针对单个对象的读取，因为底层的Sql执行语句没有差别，只是返回结果是Object还是List的区别。也没有实现分页方法，分页建议是在应用上层使用[PageHelper](https://github.com/pagehelper/Mybatis-PageHelper)，可以用Spring的AOP做到无感知插入分页。

---

1.底层无参数实际方法
```
public List selectList(String sqlName)
```
第一个select方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.select(String statement)```完全相同，作为内部的另外方法的底层执行。

---

2.底层有参数实际方法
```
public List selectList(String sqlName, Object parameter)
```
第一个select方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.select(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。

---

3.**常规调用方法**
```
public List selectEntities(Object entity, ConditionWrapper conditionWrapper, String orderBy)
```
方法名中带Entities，表名了它实现了针对实体列表的ORM操作，这是整个类最底层的实现方法，传入参数三个：
1. 单个实体的实例
2. 条件封装类
3. 排序字符串

查询时以传入的entity的自身带值的属性作为查询参数，默认操作符是 **=**。
比如实体当中有一个属性是 entityName，值为foo，则最终转化的Sql表达式(假设db规范为snake)为  entity_name='foo'。
但是，当你有不同的条件要求时，就可以单独设置并且传入*conditionWrapper*这个参数了。后面有章节[单独介绍这个参数的用法](https://github.com/matuobasyouca/simple-orm-mybatis/wiki/ConditionWrapper)，这个参数支持 **> < in like**等条件，值可以默认使用对应字段值，也可以外部指定。
你可以指定排序字符串，例如“entityName desc”

---

4.**常规调用方法**
```
public List selectEntities(Object entity)         
```
底层调用方法3，第二、第三参数默认为空

---

5.**常规调用方法**
```
public List selectEntities(Object entity, String orderBy)         
```
底层调用方法3，第二参数默认为空

---