## 9.Get-Service
Кратката Get-Service команда получава обекти, които представляват услугите на компютър, включително работещи и спрени услуги. По подразбиране, когато Get-Serviceсе изпълнява без параметри, се връщат всички услуги на локалния компютър.
Можете да насочите тази кратка команда да получава само определени услуги, като посочите името на услугата или показваното име на услугите, или можете да насочите сервизни обекти към тази кратка команда.
Пример: Избройте услугите на компютъра, които имат зависими услуги
Този пример получава услуги, които имат зависими услуги.
```cpp
Get-Service |
  Where-Object {$_.DependentServices} |
    Format-List -Property Name, DependentServices, @{
      Label="NoOfDependentServices"; Expression={$_.dependentservices.count}
    }

Name                  : AudioEndpointBuilder
DependentServices     : {AudioSrv}
NoOfDependentServices : 1

Name                  : Dhcp
DependentServices     : {WinHttpAutoProxySvc}
NoOfDependentServices : 1
---
```
Командлетът Get-Service получава всички услуги на компютъра и изпраща обектите по тръбопровода. Кратката Where-Object команда избира услугите, чието свойство DependentServices не е null.

Резултатите се изпращат по тръбопровода към Format-Listcmdlet. Параметърът Property показва името на услугата, името на зависимите услуги и изчислено свойство, което показва броя на зависимите услуги за всяка услуга.