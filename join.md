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









[转自](https://blog.csdn.net/timothyzh/article/details/89919157)