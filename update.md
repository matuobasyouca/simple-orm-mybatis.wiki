### 更新（Update）
更新方法全部以*udpate*开头，一共有五个方法。更新方法特殊的地方在于**空值/Null**的处理，所以增加了参数设置是否更新空值，默认不更新。


1.底层实际方法
```
public int update(String sqlName, Object obj)
```
第一个update方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.update(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。


2.**常规调用方法**
```
public int updateEntity(Object entity, String queryFields)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数有两个：
1. 单个实体的实例
2. 作为查询条件的类字段属性

更新实体时，属性可能分为两部分，第一部分是字段和值需要作为查询条件，第二部分是需要更新值的字段。我们将第二个参数（queryFields）拼装为查询条件，剩下的字段作为更新内容，最终形成SQL的delete语句，调用1方法执行删除。
