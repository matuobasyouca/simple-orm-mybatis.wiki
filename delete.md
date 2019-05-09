### 删除（Delete）
删除方法全部以*delete*开头，一共有两个方法

1.底层实际方法
```
public int delete(String sqlName, Object obj)
```
第一个delete方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.delete(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。


2.**常规调用方法**
```
public Object deleteEntity(Object entity, String queryFields)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数有两个：
1. 单个实体的实例
2. 作为查询条件的类字段属性

删除实体时，需要的仅仅是最终组合出的查询条件，而没有字段值需要更新，所以第二个参数拼装为查询条件，最终形成SQL的delete语句，调用1方法执行删除。
