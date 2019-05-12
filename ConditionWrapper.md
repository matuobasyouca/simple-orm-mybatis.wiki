比如查询对象时，不做任何设置时，默认是以属性名称和对应值**相等**的条件组合的。
当我们实际生产中需要其他的操作条件时，我们应该如何支持呢，这里就可以使用我们的*ConditionWrapper*类了。

ConditionWrapper的构造方法必须传入一个实体对象，因为所有的参数都需要基于实体对象的类结构。为了能够方便的使用，所以我们设置成为chained invocation（链式调用）的使用模式。就是方法可以无限的连续下去，我们来看一段实例代码：
```
        ConditionWrapper conditionWrapper = new ConditionWrapper(entity);
        baseDao.selectEntities(entity,
                conditionWrapper
                .eq("entityName")
                .gt("entityNum", JsqlUtils.convertValueType(3))
                .le("entityIndex",JsqlUtils.convertValueType(9L))
                .in("entityType", JsqlUtils.convertValueTypeList(new Object[]{1,2,3})),
                "id desc"
                );
```