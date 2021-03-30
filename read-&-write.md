csv
===
scala
---
* write yarn集群默认写到hdfs里:  
`df.write.option("header",value=true).mode(SaveMode.Append).csv("/user/test.csv")`
* read 不写schema默认全是StringType:
```
val sch=StructType(List(StructField("col1",DataTypes.IntegerType),StructField("col2",DataTypes.StringType)))
spark.read.schema(sch).option("header",value=true).csv("/user/test.csv")
```

parquet
===
scala
---
* write 按日期分区存:
```
df.withColumn("date",date_format($"date","yyyy-MM-dd"))
.repartition($"date")
.write.mode(SaveMode.Overwrite)
.partitionBy("date")
.parquet("/apps/hive/warehouse/test.db/test/date=${dateStr}")
```
* read hdfs路径:   
`spark.read.parquet("/apps/hive/warehouse/test.db/test")`