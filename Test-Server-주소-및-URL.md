Test 서버 URL입니다.

http://143.248.48.156:5500/

## 관리자 페이지(/admin/)
- 그냥 웹페이지에서 접속하면 됩니다.


## 세탁방 정보(/place)
- GET, POST
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d
- 일반 사용자가 세탁기 정보를 추가 사용할 필요 없으므로 POST는 쓰지 않는걸로
- 필터링 기능 (원하는 정보를 다음과 같은 형식으로 필터링해서 가져올 수 있음)

  /place/?location=Sejong-7-2F 


## 세탁기 정보(/machine)
- GET, POST
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d
- 일반 사용자가 세탁기 정보를 추가 사용할 필요 없으므로 POST는 쓰지 않는걸로
- 필터링 기능 (원하는 정보를 다음과 같은 형식으로 필터링해서 가져올 수 있음)

  /machine/?serialNum=12345678

  `/machine/?location=42` (세탁방의 ID)

  /machine/?inUse=True

  /machine/?isBroken=True
 

## 고장정보(/failure/)
- GET, POST
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d
- POST 요청 body 예제 

{
"machine":"12345678","type":"2","comment": "Not working....", "reporterId":"loginluv"
}

- 필터링 기능 (원하는 정보를 다음과 같은 형식으로 필터링해서 가져올 수 있음)

  /failure/?reporterId=loginluv 

  /failure/?type=1

  /failure/?machine=12345678



## 가이드 (/userguide/)
- GET
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d


## 외부서비스 (/alternative/)
- GET
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d


## 예약정보 (/reservation/)
- 가능한 요청 형식 : GET, POST, HEAD, OPTIONS
- 헤더에 들어갈 내용 : 

    Authorization:Token 4ede4f0d0d4753b9d218d250f10c42e90efa262d

- POST 요청 형식 예제

{
"machine":"12345678", "scheduledAt":"2017-06-05 14:00:00", "userId":"loginluv"
}

- 필터링 기능 (원하는 정보를 다음과 같은 형식으로 필터링해서 가져올 수 있음)

  /reservation/?userId=loginluv 

  /reservation/?machine=12345678



## 사용자 등록 (/rest-auth/registration/)
- 가능한 요청 형식 : POST
- POST 요청 형식 예제 

{
"username":"sunnn", "email":"sunnn@kaist.ac.kr","password1":"sunnnsunnn","password2":"sunnnsunnn"
}

- 응답 예제

{
  "key": "d4e9f4ed93fdec919f23e217bd66a0c682d550d6"
}

=> 해당 키를 받으면 이를 Header에 넣어서 다른 API에 접근할 수 있음


## 로그인 (/rest-auth/login/)
- POST 요청 형식 예제 

{
"username":"sunnn", "email":"sunnn@kaist.ac.kr","password":"sunnnsunnn"
}


- 응답 예제

{
  "key": "d4e9f4ed93fdec919f23e217bd66a0c682d550d6"
}

=> 해당 키를 받으면 이를 Header에 넣어서 다른 API에 접근할 수 있음


## 로그아웃 (POST) (rest-auth/logout/)
- 로그인 상태에서 해당 URL로 POST 요청 보내면 로그아웃 됨

## 패스워드변경 (/rest-auth/password/change/)
- POST 요청
- POST 요청 형식 예제
{"new_password1":"dlagudtjs","new_password2":"dlagudtjs"}



위 url을 사용하면 GET, POST 등등의 메시지를 보낼 수 있습니다.
현재 서버쪽도 앞으로 변경사항이 많으니, 테스트 정도로만 사용해주시면 될것 같습니다.

https://github.com/incremental-binary/launduler-server/wiki/Django-Model-v3
참고
