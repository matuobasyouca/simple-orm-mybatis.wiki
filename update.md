### 更新（Update）
更新方法全部以*udpate*开头，一共有五个方法。更新方法特殊的地方在于**空值/Null**的处理，所以增加了参数设置是否更新空值，默认不更新。
需要预先说明枚举类型 *ValueUpdatePolicy* 更新策略的概念

```
public enum ValueUpdatePolicy {
    /**
     * 不更新空值,不更新NULL
     */
    NOT_EMPTY_NOT_NULL,

    /**
     * 更新空值,不更新NULL
     */
    WITH_EMPTY_NOT_NULL,

    /**
     * 不更新空值,更新NULL
     */
    NOT_EMPTY_WITH_NULL,

    /**
     * 更新空值,更新NULL
     */
    WITH_EMPTY_WITH_NULL,
}
```

---

1.底层实际方法
```
public int update(String sqlName, Object obj)
```
第一个update方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.update(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。

---

2.**常规调用方法**
```
public int updateEntity(Object entity, String queryFields)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数有两个：
1. 单个实体的实例
2. 作为查询条件的类字段属性

更新实体时，属性可能分为两部分，第一部分是字段和值需要作为查询条件，第二部分是需要更新值的字段。我们将第二个参数（queryFields）拼装为查询条件，剩下的字段作为更新内容，最终形成SQL的delete语句，调用1方法执行删除。

---

3.**常规调用方法**
```
public int updateEntity(Object entity, String queryFields, ValueUpdatePolicy valueUpdatePolicy)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数有三个：
1. 单个实体的实例
2. 作为查询条件的类字段属性
3. 更新操作时的更新策略枚举类型，这里只针对没有值的栏位

方法2实际也是调用本方法，只是第三个参数默认是true。

---

4.**常规调用方法**
```
public void updateEntities(List<?> entities, String queryFields) 
```
方法名中带Entities，表名了它实现了针对实体列表的ORM操作，传入参数有两个：
1. 单个实体的实例
2. 作为查询条件的类字段属性

本方法实际上是调用了方法2，因为不像insert可以多参数，update没有底层的批量机制，而且传入的List中更新的参数不一定相同，所以PrepareStatement也不一定能够起到效果。

---

5.**常规调用方法**
```
public void updateEntities(List<?> entities, String queryFields, ValueUpdatePolicy valueUpdatePolicy) 
```
方法名中带Entities，表名了它实现了针对实体列表的ORM操作，传入参数有三个：
1. 单个实体的实例
2. 作为查询条件的类字段属性
3. 更新操作时的更新策略枚举类型，这里只针对没有值的栏位

和方法4类似，本方法实际上是调用了方法3