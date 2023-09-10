# 🧑‍💻Account API
### ✅ `POST` &nbsp; /accounts/signin
```
유저 로그인 api
반환받은 accessToken은 로그인 이후 모든 api 요청 시 header에 Authorization으로 달아줘야함
```
request body

|name|type|example|
|------|---|---|
|email|String|example@gmail.com|
|password|String|ex!password|

response body

|name|type|example|
|------|---|---|
|accessToken|String|Bearer sodkSekdn!dlcxdn|
|refreshToken|String|sl@#skdnSDCKckdnS|

<br>

### ✅ `POST` &nbsp; /accounts/signup
```
유저 회원가입 api
```
request body

|name|type|example|
|------|---|---|
|name|String|happyCat|
|email|String|example@gmail.com|
|password|String|ex!password|

response body

|name|type|example|
|------|---|---|
|name|String|happyCat|
|message|String|성공적으로 회원가입 되셨습니다.|

<br>

### ✅ `GET` &nbsp; /accounts/profile
```
현재 로그인한 유저의 프로필 정보 반환 (이메일도 표시)
```
response body

|name|type|example|
|------|---|---|
|nickname|String|happyCat|
|email|String|example@gmail.com|

<br><br>

# 🤔Question API
### ✅ `GET` &nbsp; /questions/categories/{category}
```
category에 해당하는 질문리스트 반환
```
response body(중첩 Json)

|name|type|example|
|------|---|---|
|questionId|Long|21|
|title|String|Spring DI에 대해 알려주세요|
|category|String|네트워크|

<br>

### ✅ `GET` &nbsp; /questions/{questionId}
```
특정 질문 상세정보 반환
```

**request header**
```json
{
  Authorization:"Bearer Token";
}
```

**response body**
```json
{
    "questionId": 1,
    "title": "네트워크 7계층이란?",
    "answers": [
        {
            "answerId": 1,
            "type": "TYPE_ANSWER",
            "account": {
                "name": "kim56849",
                "email": "kims56849@ewhain.net"
            },
            "content": "저도 모릅니다",
            "heartCount": 1,
            "createdAt": null,
            "modifiedAt": null,
            "isHearted": false,
            "isMine": false
        },
        {
            "answerId": 2,
            "type": "TYPE_ANSWER",
            "account": {
                "name": "안녕",
                "email": "hello@gmail.com"
            },
            "content": "저도!",
            "heartCount": 1,
            "createdAt": null,
            "modifiedAt": null,
            "isHearted": false,
            "isMine": false
        }
    ]
}
```

<br>

### ✅ `GET` &nbsp; /questions/main
```
메인 화면에 사용되는 Question 반환
```

response body
```json
{
    "questionZip": {
        "category": "CATEGORY_OS",
        "questions": [
            {
                "questionId": 12,
                "title": "프로세스와 스레드의 차이는 무엇인가요?",
                "category": "CATEGORY_OS"
            },
            {
                "questionId": 13,
                "title": "컨텍스트 스위칭에 대해 설명해보세요.",
                "category": "CATEGORY_OS"
            },
            {
                "questionId": 14,
                "title": "교착상태(Dead Lock)란 무엇인가요?",
                "category": "CATEGORY_OS"
            },
            {
                "questionId": 15,
                "title": "교착상태 발생조건과 해결법에 대해서 설명해주세요.",
                "category": "CATEGORY_OS"
            },
            {
                "questionId": 16,
                "title": "경쟁 상태(Race Condition)란 무엇인가요?",
                "category": "CATEGORY_OS"
            }
        ]
    },
    "questionDaily": {
        "questionId": 7,
        "title": "DNS가 무엇인가요?",
        "category": "CATEGORY_NW"
    }
}
```

<br><br>

# 🧑‍💻Answer API
### ✅ `POST` &nbsp; /answers

|name|type|example|
|------|---|---|
|questionId|Long|12|
|content|String|잘 모르겠습니다.|


### ✅ `GET` &nbsp; /answers/me
```
내가 쓴 답변 리스트 반환
```

response body
```json
[
    {
        "answerId": 1,
        "type": "TYPE_ANSWER",
        "account": {
            "name": "시연",
            "email": "ashley_0726@naver.com"
        },
        "content": "모르겠습니다",
        "heartCount": 1,
        "createdAt": "2023-08-29T21:05:36.225424",
        "modifiedAt": "2023-08-29T21:05:36.225424"
    },
    {
        "answerId": 2,
        "type": "TYPE_ANSWER",
        "account": {
            "name": "시연",
            "email": "ashley_0726@naver.com"
        },
        "content": "모르겠습니다 진짜루..",
        "heartCount": 1,
        "createdAt": "2023-08-29T21:05:46.282517",
        "modifiedAt": "2023-08-29T21:05:46.282517"
    }
]
```

<br>

### ✅ `PUT` &nbsp; /answers/{answerId}
```
특정 답변에 대한 수정 전송
```
request body

|name|type|example|
|------|---|---|
|content|String|잘 모르겠습니다! :)|

response body

```json
{
  "answerId": 0,
  "type": "TYPE_ANSWER",
  "account": {
    "name": "string",
    "email": "string"
  },
  "content": "string",
  "heartCount": 0,
  "createdAt": "2023-08-30T15:42:28.828Z",
  "modifiedAt": "2023-08-30T15:42:28.828Z"
}
```

<br><br>

# 💚Heart API
### ✅ `POST` &nbsp; /hearts/{answerId}
```
좋아요 누르기
답변이 isHearted == false인 경우 호출
```

response body

|name|type|example|
|------|---|---|
|answerId|Long|2|

<br>

### ✅ `DELETE` &nbsp; /hearts/{answerId}
```
좋아요 취소하기
답변이 isHearted == true인 경우 호출
```

response body

|name|type|example|
|------|---|---|
|answerId|Long|2|

<br>