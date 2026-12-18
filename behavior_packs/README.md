# このワールドをベースにする方々へ
**ここに、自作のリソースパックを入れてください**
```uml
@startuml
class Car {
  - String model
  - int year
  + void start()
  + void stop()
}
class Driver {
  - String name
  + void drive(car)
}
Driver --> Car : drives
@enduml
```
