比如查询对象时，不做任何设置时，默认是以属性名称和对应值**相等**的条件组合的。
当我们实际生产中需要其他的操作条件时，我们应该如何支持呢，这里就可以使用我们的*ConditionWrapper*类了。

ConditionWrapper的构造方法必须传入一个实体对象，因为所有的参数都需要基于实体对象的类结构。为了能够方便的使用，所以我们设置成为chained invocation（链式调用）的使用模式，使得方法可以无限的连续下去，我们来看一段实例代码：
```
baseDao.selectEntities(entity,
        new ConditionWrapper(entity)
        .eq("entityName")
        .gt("entityNum", JsqlUtils.convertValueType(3))
        .le("entityIndex",JsqlUtils.convertValueType(9L))
        .in("entityType", JsqlUtils.convertValueTypeList(new Object[]{1,2,3})),
        "id desc"
        );
```
我们也来看下selectEntities的接口方法
```
/**
 * 添加外部条件的简单加载实体对象
 *
 * @param entity           待操作实体
 * @param conditionWrapper 外部封装条件
 * @param orderBy          排序字段
 * @return 返回实体列表
 */
public List selectEntities(Object entity, ConditionWrapper conditionWrapper, String orderBy) 
```
这样就达到了自定义条件的目的。

---

目前ConditionWrapper支持的自定义条件包括：
- eq：相等
- ge：大于等于
- gt：大于
- le：小于等于
- lt：小于
- in：包含
- notIn：不包含

所有的自定条件都包括俩种方法：
1. 一个参数，只有属性名称。会将属性名称的值作为条件的右侧内容转换为Sql条件。
2. 两个参数，属性名称和值。这样用给定的值作为条件的右侧内容转换为Sql条件。
