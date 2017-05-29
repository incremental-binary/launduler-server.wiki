![](https://github.com/logonluv/DataStructure/blob/master/DjangoModelv1.PNG)

* 표시는 Primary Key를 의미


모델과 그에 해당하는 필드는 아래와 같음.

place
  - location
  - operation time
  
machineUser
  - UserID
  - passwd
  - name
  - location

Machine
  - id
  - serialNum
  - location
  - inUse
  - isBroken
  
reservation
  - MachineSerialNum
  - date
  - userID
  
Failure
  - id
  - machine
  - type
  - comment
  - reporterId
  - isFixed
  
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
