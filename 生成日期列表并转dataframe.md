scala
---
```
import java.time.{Year,LocalDate}
val year=2016
val daysInYear=if (Year.of(year).isLeap) 366 else 365
val data=for (i <- 0 until daysInYear) yield LocalDate.of(year,1,1).plusDays(i).toString
data.toDF("date").show()

```
spark dayofweek
```
周一 2 周二 3 周三 4 周四 5 周五 6 周六 7 周日 1
```