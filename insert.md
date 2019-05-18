
### 新增（Insert）
新增方法全部都以 *insert* 开头，一共有三个方法：

---

1.底层执行方法
```
public int insert(String sqlName, Object obj)
```
第一个insert方法是基础方法，与 ```org.apache.ibatis.session.SqlSession.insert(String statement, Object parameter)```完全相同，作为内部的另外方法的底层执行。

---

2.**常规单实体插入方法**
```
public <T> T insertEntity(T entity)
```
方法名中带Entity，表名了它实现了针对实体的ORM操作，传入参数为单个实体的实例，内部使用反射方法直接读取字段以及属性，最终形成SQL的insert语句，调用1方法执行入库。
如果有自增主键，最终会返回带自增主键的实体，**但是主键名称必须是id**。

---

3.**常规实体列表插入方法**
```
public <T> List<T> insertEntities(List<T> entities)
```
本方法是批量插入实例的方法，传入参数是实体的实例列表，最终转换出的SQL是```insert into (cols) values (values1),(values2)...(valuesN)```
如果有自增主键，最终会返回带自增主键的实体列表，**但是主键名称必须是id**。