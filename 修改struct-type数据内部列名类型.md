* sparksql: `Select cast(up_nums as array<struct<pre_day:integer,up_num:double>>) as up_nums from table`
* spark-scala: `df.withColumn("up_nums",$"up_nums".cast("array<struct<pre_day:integer,up_num:double>>"))`
