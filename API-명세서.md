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
    "category": "CATEGORY_NW",
    "questions": [
        {
            "questionId": 1,
            "title": "OSI 7계층에 대해 설명해주세요.",
            "category": "CATEGORY_NW"
        },
        {
            "questionId": 2,
            "title": "HTTP와 HTTPS의 차이점은 무엇인가요?",
            "category": "CATEGORY_NW"
        },
        {
            "questionId": 3,
            "title": "쿠키(Cookie)와 세션(Session)의 차이점에 대해 말해주세요.",
            "category": "CATEGORY_NW"
        },
        {
            "questionId": 4,
            "title": "www.naver.com에 접속할 때 생기는 과정에 대해 설명해주세요. ",
            "category": "CATEGORY_NW"
        },
        {
            "questionId": 5,
            "title": "TCP와 UDP의 차이를 설명해주세요.",
            "category": "CATEGORY_NW"
        }
    ]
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

# 📷Interview API
### `POST` &nbsp; /interviews/new
```
면접보길 원하는 카테고리 리스트 전송받은 후
인터뷰 id 반환
```
request body

|name|type|example|
|------|---|---|
|category|String|네트워크,운영체제,Spring|

response body

|name|type|example|
|------|---|---|
|interview_id|Long|8|

<br>

### `GET` &nbsp; /interviews/{interview_id}
```
특정 모의면접 상세정보 반환
```
response body(중첩 Json)

|name|type|example|
|------|---|---|
|interview_question_id|Long|8|
|title|String|프로세스의 구조에 대해 말씀해주세요|

### `POST` &nbsp; /interviews/{interview_question_id}/answer
```
특정 모의면접에서 한가지 질문에 대한 답변mp3 파일 전송
{interview_question_id}_숫자.mp3 형식으로 획일화
숫자 -> 0은 기존질문 답변, 1-3은 꼬리질문
```
request body

|name|type|example|
|------|---|---|
|answer|multipartFile|{interview_question_id}_0.mp3|

response body

|name|type|example|
|------|---|---|
|message|String|전송완료됐습니다.|

<br>

### `GET` &nbsp; /interviews/{interview_id}/result
```
나의 모의면접 결과 반환
```
response body(중첩 Json)

|name|type|example|
|------|---|---|
|question_id|Long|12|
|answer|String|프로세스의 구조는 data, stack, code로 구성됐습니다.|
|gpt_answer|String|프로세스의 구조는 data, heap, stack, code 총 4가지로 구성됐습니다.|
|additional_question_1|String|stack의 역할이 무엇인가요?|
|additional_answer_1|String|stack은 임시 데이터를 관리합니다.|
|additional_question_2|null|null|
|additional_answer_2|null|null|
|additional_question_3|null|null|
|additional_answer_3|null|null|

<br>
