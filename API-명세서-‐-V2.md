```
기존 api: ✅, 신규 api: 💎, 수정중인 api: ⚒️, 수정된 api: ✍🏻
```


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

**존재하지 않는 계정일 때**
```
{
    "status": 0,
    "error": null,
    "code": "INTERNAL_SERVER_ERROR",
    "message": null,
    "details": "abds@gmail.com: 존재하지 않는 계정입니다"
}
```

**비밀번호가 올바르지 않다면**
```
{
    "status": 0,
    "error": null,
    "code": "INTERNAL_SERVER_ERROR",
    "message": null,
    "details": "비밀번호가 올바르지 않습니다."
}
```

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

중복된 회원가입 일 때
```json
{
    "status": 0,
    "error": null,
    "code": "INTERNAL_SERVER_ERROR",
    "message": null,
    "details": "이미 계정이 존재합니다."
}
```

<br>

### 💎 `DELETE` &nbsp; /accounts/

```
유저 회원탈퇴 api
```

response body

```json
{
    "account": {
                "id": 40,
        "name": "애슐리",
        "email": "ashley@gmail.com",
        "password": "$2a$10$0fSsKYPgTPwgrO3AwKPGfeY4V50UajBGD7xL4dSsZZF2t./P95ovC",
        "profile": "https://images.unsplash.com/photo-1575936123452-b67c3203c357?auto=format&fit=crop&q=80&w=1000&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8aW1hZ2V8ZW58MHx8MHx8fDA%3D",
        "isDeleted": true

    },
    "message": "성공적으로 회원탈퇴를 완료했습니다."
}
```


<br>

### 💎 `GET` &nbsp; /accounts/reissue
```
토큰 재발급 api
```

request header
```
  "Authorization": "refresh token"
```

response body

|name|type|example|
|------|---|---|
|accessToken|String|Bearer sodkSekdn!dlcxdn|
|refreshToken|String|sl@#skdnSDCKckdnS(기존 리프레시 토큰 그대로)|

<br>

### 💎 `GET` &nbsp; /accounts/logout
```
로그아웃 api
```

request header
```
  "Authorization": "refresh token"
```

response body

|name|type|example|
|------|---|---|
|email|String|siyeon@gmail.com|
|message|String|성공적으로 로그아웃했습니다.|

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
|profile|String|https://profile.jpg|

<br>

### ✅ `PUT` &nbsp; /accounts/profile
```
계정의 프로필을 수정합니다. 아래 세 request 필드가 모두 채워져 있어야 합니다.
```
request body

|name|type|example|
|------|---|---|
|name|String|happyCat|
|email|String|example@gmail.com|
|profile|String|https://profile.jpg|

response body

|name|type|example|
|------|---|---|
|name|String|happyCat|
|email|String|example@gmail.com|
|profile|String|https://profile.jpg|

<br>

## JWT 만료 시 에러

```json
{
    "status": 500,
    "error": "JWT expired at 2023-09-23T06:50:01Z. Current time: 2023-09-25T06:37:30Z, a difference of 172049438 milliseconds.  Allowed clock skew: 0 milliseconds.",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "JWT expired at 2023-09-23T06:50:01Z. Current time: 2023-09-25T06:37:30Z, a difference of 172049438 milliseconds.  Allowed clock skew: 0 milliseconds.",
    "details": "JWT EXPIRED"
}
```

<br><br>

# 🤔 Question API
```
question entity에 새로운 애트리뷰트 추가됨
isMine: boolean
type: string(TYPE_QCARD(QCARD에서 제공하는 질문), TYPE_CUSTOM(유저가 등록하는 질문))
category: string(TYPE_ETC 추가)
```

### 💎 `POST` &nbsp; /questions
```
커스텀 질문 생성
```

request body
|name|type|example|
|------|---|---|
|title|String|Spring DI에 대해 알려주세요|
|category|String|CATEGORY_NW|

<br>


### ✍🏻 `GET` &nbsp; /questions?type={type}&category={category}&mine={true|false}&size={size}&page={page}
```
question을 검색하여 관련 데이터를 반환하는 api
```

request param
|name|type|example|
|------|---|---|
|category|String|category enum(예시: CATEGORY_NW)|
|type|String|type enum(예시: TYPE_QCARD 혹은 TYPE_CUSTOM)|
|mine|boolean|사용자가 만든 질문인지 아닌지 표시|
|size|number|한 페이지에 들어가는 question의 개수(예시: 10)|
|page|number|size에 따른 page의 숫자(예시: 2)|

response body
|name|type|example|
|------|---|---|
|contents|list|----|
|id|number|question의 고유 번호|
|title|string|question의 제목|
|category|string|question의 카테고리 enum|
|mine|Boolean|사용자가 등록한 질문인지 아닌지 여부|
|type|string|질문의 제공자에 따른 타입(TYPE_QCARD | TYPE_CUSTOM)|
|pageable|object|----|
|totalPages|number|총 페이지 개수|
|totalElements|number|총 데이터 개수|
|last|boolean|마지막 페이지인지 아닌지 여부
|size|number|현재 페이스의 개수|
|first|boolean|첫번째 페이지인지 아닌지 여부|
|empty|boolean|비어있는지 아닌지 여부

```json
{
    "content": [
        {
            "questionId": 119,
            "title": "커스텀 질문",
            "category": "CATEGORY_NW",
            "type": "TYPE_CUSTOM",
            "account": {
                "name": "시연",
                "email": "ashley@gmail.com"
            },
            "isMine": true
        },
        {
            "questionId": 120,
            "title": "내꺼아닌 커스텀",
            "category": "CATEGORY_OS",
            "type": "TYPE_CUSTOM",
            "account": {
                "name": "시연",
                "email": "ashleytest@gmail.com"
            },
            "isMine": false
        }
    ],
    "pageable": {
        "sort": {
            "unsorted": true,
            "empty": true,
            "sorted": false
        },
        "offset": 0,
        "pageNumber": 0,
        "pageSize": 2,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 3,
    "totalElements": 5,
    "last": false,
    "numberOfElements": 2,
    "size": 2,
    "number": 0,
    "sort": {
        "unsorted": true,
        "empty": true,
        "sorted": false
    },
    "first": true,
    "empty": false
}
```

<br>

### ✍🏻 `GET` &nbsp; /questions/{questionId}?sort={SORT_HEART, SORT_RECENT}
```
특정 질문 상세정보 정렬하여 반환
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
    "question": {
        "id": 46,
        "title": "List와 Tuple의 차이에 대해 설명해주세요.",
        "category": "CATEGORY_PYTHON",
        "isMine": false,
        "type": TYPE_QCARD
    },
    "gpt": {
        "answerId": 119,
        "type": "TYPE_GPT",
        "account": null,
        "content": "List와 Tuple은 둘 다 파이썬에서 사용되는 데이터 구조입니다. 그러나 두 가지의 주요한 차이점이 있습니다.\n\n1. 가변성 (Mutability):\n- List는 가변적(mutable)입니다. 즉, List의 요소를 추가, 삭제, 수정할 수 있습니다.\n- Tuple은 불변적(immutable)입니다. 즉, Tuple의 요소를 변경할 수 없습니다. 한 번 생성된 Tuple은 수정할 수 없습니다.\n\n2. 표기법 (Syntax):\n- List는 대괄호([])로 둘러싸여 있습니다. 예를 들어, [1, 2, 3]은 List입니다.\n- Tuple은 소괄호(())로 둘러싸여 있습니다. 예를 들어, (1, 2, 3)은 Tuple입니다.\n\n이러한 차이점으로 인해 List는 동적인 데이터를 저장하고 관리하는 데 사용되는 반면, Tuple은 불변성과 구조적인 데이터를 저장하는 데 사용됩니다. List는 요소를 추가, 삭제, 수정할 수 있기 때문에 데이터의 변경이 필요한 경우에 유용합니다. Tuple은 변경이 필요하지 않은 데이터를 저장하는 데 사용되며, 일반적으로 함수의 반환 값이나 여러 값을 그룹화하는 데 사용됩니다. 또한 Tuple은 List보다 메모리를 더 적게 사용하고, 요소에 접근하는 속도가 더 빠릅니다.",
        "heartCount": null,
        "createdAt": null,
        "modifiedAt": null,
        "isHearted": null,
        "isMine": null
    },
    "answers": [
        {
            "answerId": 2,
            "type": "TYPE_ANSWER",
            "account": {
                "name": "test",
                "email": "test@gmail.com"
            },
            "content": "입력",
            "heartCount": 0,
            "createdAt": "2023-09-03T12:32:34",
            "modifiedAt": "2023-09-03T12:32:34",
            "isHearted": false,
            "isMine": false
        }
    ]
}
```

<br>

### ✍🏻 `GET` &nbsp; /questions/main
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
                "category": "CATEGORY_OS",
                "account": null,
                "isMine": false,
                "type": TYPE_DEFAULT
            },
            {
                "questionId": 13,
                "title": "컨텍스트 스위칭에 대해 설명해보세요.",
                "category": "CATEGORY_OS",
                "account": null,
                "isMine": false,
                "type": TYPE_DEFAULT
            },
            {
                "questionId": 14,
                "title": "교착상태(Dead Lock)란 무엇인가요?",
                "category": "CATEGORY_OS",
                "account": null,
                "isMine": false,
                "type": TYPE_DEFAULT
            },
            {
                "questionId": 15,
                "title": "교착상태 발생조건과 해결법에 대해서 설명해주세요.",
                "category": "CATEGORY_OS",
                "account": null,
                "isMine": false,
                "type": TYPE_DEFAULT
            },
            {
                "questionId": 16,
                "title": "경쟁 상태(Race Condition)란 무엇인가요?",
                "category": "CATEGORY_OS",
                "account": null,
                "isMine": false,
                "type": TYPE_DEFAULT
            }
        ]
    },
    "questionDaily": {
        "questionId": 7,
        "title": "DNS가 무엇인가요?",
        "category": "CATEGORY_NW",
        "account": null,
        "isMine": false,
        "type": TYPE_DEFAULT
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

Request Param
name|type|example|
|------|---|---|
|category|enum|`CATEGORY_NW`, `CATEGORY_OS`|

response body
```json
{
  [
    {
        "question": {
            "id": 1,
            "title": "OSI 7계층에 대해 설명해주세요.",
            "category": "CATEGORY_NW"
        },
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
      "question": {
            "id": 3,
            "title": "프로세스에 대해 설명해주세요.",
            "category": "CATEGORY_OS"
       }, 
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
}
  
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

# 💚 Heart API
### ✅ `POST` &nbsp; /hearts/{answerId}
```
좋아요 누르기
답변이 isHearted == false인 경우 호출
```

**request header**
```json
{
  Authorization:"Bearer Token";
}
```

<br>

response body

|name|type|example|
|------|---|---|
|answerId|Long|2|

<br>

### ✅ `DELETE` &nbsp; /hearts/{answerId}
**request header**

```
좋아요 취소하기
답변이 isHearted == true인 경우 호출
```

<br>

```json
{
  Authorization:"Bearer Token";
}
```

response body

|name|type|example|
|------|---|---|
|answerId|Long|2|

<br>