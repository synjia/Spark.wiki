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

* inner join:``
* full join:``
* left outer join:``
* right outer join:``
* left semi join:``
* left anti join:``









[转自](https://blog.csdn.net/timothyzh/article/details/89919157)