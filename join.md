join
===
数据实例：
---
```
val EmployeeDF = Seq[(String, Integer)]( 
  ("Rafferty", 31),
  ("Timothy", 32),
  ("Jones", 33),
  ("Heisenberg", 33),
  ("Robinson", 34),
  ("Smith", 34),
  ("Williams", null)
).toDF("LastName", "DepartmentID")


val DepartmentDF = Seq[(Integer, String)](
  (31, "Sales"),
  (33, "Engineering"),
  (34, "Clerical"),
  (35, "Marketing"),
  (null, "CEO")
).toDF("DepartmentID", "DepartmentName")
```

******************************************

常见列名相等join：
---
null值是关系列通常认为是不相等的，若要认为关系列null值相等可以用下面关系列不相等关系中的 `<=>`来表示
* inner join:inner不考虑key为null的
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"inner").show()
```
* full join:
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"full_outer").show()
```
* left outer join:
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"left_outer").show()
```
* right outer join:
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"right_outer").show()
```
* left semi join:
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"left_semi").show()
```
* left anti join:anti 差集  left_anti+left_semi得left表
```
EmployeeDF.join(DepartmentDF,Seq("DepartmentID"),"left_anti").show()
```
![join1](https://github.com/synjia/Spark/blob/master/join/join001.png)

******************************************

cross join:
---
* cross join:不需要相等条件
```
EmployeeDF.crossJoin(DepartmentDF).show(Integer.MAX_VALUE)
```
关系列名不相等：
---
新数据：
```val ExDF = Seq[(Integer, String)](
  (31, "Sales"),
  (33, "Engineering"),
  (34, "Clerical"),
  (35, "Marketing"),
  (null, "CEO")
).toDF("ExID", "DepartmentName")
```
列不相等join：
```
EmployeeDF.join(ExDF, $"DepartmentID"===$"ExID").show
EmployeeDF.join(ExDF, EmployeeDF("DepartmentID")===ExDF("ExID")).show
EmployeeDF.join(ExDF, 'DepartmentID==='ExID).show
```
值不相等join：
---
* 关系运算符：>, >=, <, <=, =!=, ===, <=>
* 逻辑运算符：&&, ||, ! (unary_!)
```
EmployeeDF.join(DepartmentDF, EmployeeDF("DepartmentID")>DepartmentDF("DepartmentID")).show
```
null值join：
---
```
EmployeeDF.join(DepartmentDF, EmployeeDF("DepartmentID")<=>DepartmentDF("DepartmentID")).show
```
![join2](https://github.com/synjia/Spark/blob/master/join/join002.jpeg)

******************************************

join条件放where里：
---
```
EmployeeDF.crossJoin(DepartmentDF).where(EmployeeDF("DepartmentID") === DepartmentDF("DepartmentID")).show
EmployeeDF.join(DepartmentDF).where(EmployeeDF("DepartmentID") === DepartmentDF("DepartmentID")).show
```
![join3](https://github.com/synjia/Spark/blob/master/join/join003.jpeg)

******************************************

[转自](https://blog.csdn.net/timothyzh/article/details/89919157)