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

machine
  - MachineSerialNum
  - location
  - inUse
  - isFailure
  
reservation
  - MachineSerialNum
  - date
  - userID
  
failure
  - failureID
  - MachineSerialNum
  - comment
  - reporter
  - isFixed
  
userguide
  - title
  - contents
  
alternativeService
  - ServiceName
  - location
  - phone
  - price
  

아직 메소드는 정해지지 않음.
