### 查询（Select）
查询方法全部以*select*开头，一共有五个方法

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

3.