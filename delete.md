### 删除（Delete）
删除方法全部以*delete*开头，一共有三个方法
1.
```
public int delete(String sqlName, Object obj)
```
第一个delete方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.delete(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。

2.
```
public Object deleteEntity(Object entity, String queryFields)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数有两个：
1. 单个实体的实例
2. 作为查询条件的类字段属性
为单个实体的实例，内部使用反射方法直接读取字段以及属性，最终形成SQL的insert语句，调用1方法执行入库。

3.
```
public List insertEntity(List<?> entities)
```
本方法是批量插入实例的方法，传入参数是实体的实例列表，最终转换出的SQL是```insert into (cols) values (values1),(values2)...(valuesN)```
