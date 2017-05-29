* [Note] 일부 Field의 이름이 변경되었음 확인 바람.
* [Note2] MachineUser와 Failure도 연결되어야 함
* [Note3] 각 model의 "id" field는 default로 생성되며 unique한 값을 가짐
* 별표 표시는 primary key를 의미

![](https://github.com/logonluv/DataStructure/blob/master/DjangoModelv1.PNG)


모델과 그에 해당하는 필드는 아래와 같음.

Place
  - id
  - location <-> Machine.location
  - operationTime
  
MachineUser
  - id
  - userId
  - email <-> Reservation.userId, Failure.reporterId
  - password
  - name
  - (location) <-> Place.location

Machine
  - id
  - serialNum <-> Failure.machine, Reservation.machine
  - location <-> Place.location
  - inUse
  - isBroken <-> inverted relation with Failure.isFixed
  
Reservation
  - id
  - machine <-> Machine.serialNum
  - date
  - userId <-> MachineUser.email
  
Failure
  - id
  - machine <-> Machine.serialNum
  - type
  - comment
  - reporterId <-> MachineUser.email
  - isFixed <-> inverted relation with Machine.isBroken
  
Userguide
  - id
  - guideName
  - content
  
Alternative
  - id
  - serviceName
  - location
  - phoneNum
  - price
  

아직 메소드는 정해지지 않음.
