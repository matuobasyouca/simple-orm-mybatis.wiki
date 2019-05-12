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

更新实体时，属性可能分为两部分，第一部分是字段和值需要作为查询条件，第二部分是需要更新值的字段。我们将第二个参数（queryFields）拼装为查询条件，剩下的字段作为更新内容，最终形成SQL的delete语句，调用1方法执行删除。

---