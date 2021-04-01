scala
---
```
import java.time.{Year,LocalDate}
val year=2016
val daysInYear=if (Year.of(year).isLeap) 366 else 365
val data=for (i <- 0 until daysInYear) yield LocalDate.of(year,1,1).plusDays(i).toString
data.toDF("date").show()

```