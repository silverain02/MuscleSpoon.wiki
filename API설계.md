# 회원관리

## <회원가입>
```
POST /auth/join
```

- **Request Data**

```
{
	"userId": 회원 ID, (string)
	"password": 회원 비밀번호, (string)
	"name": 회원 이름, (string)
	"gender": 회원 성별, (string)
	"age": 회원 나이, (int)
	"height": 회원 키, (fraction)
	"weight": 회원 몸무계 (fraction)
}
```

```
{
	"userId": "silverain", (string)
	"password": "gogoring12@", (string)
	"name": "이은비", (string)
	"gender": "female", (string)
	"age": 23, (int)
	"height": 160, (fraction)
	"weight": 50 (fraction)
}
```

- **Response Data `201`**
    
    없음
    

## <아이디 중복 확인>
```
POST /auth/join/id-check
```

- **Request Data**

```
{
	"userId": 회원 ID (string)
}
```

```
{
	"userId": "silverain" (string)
}
```

- **Response Data `200`**
    
    없음
    

## <로그인>
```
POST /auth/login
```

- **Request Data**

```
{
	"userId": 회원 ID, (string)
	"password": 회원 비밀번호, (string)
}
```

```
{
	"userId": "silverain", (string)
	"password": "gogoring12@" (string)
}
```

- **Response Data `200`**
    
    없음
    

# 프로필

## <개인정보 조회>
```
GET /profile/?id
```

- **Request Data**

```
{
	"userId": 회원 ID (string)
}
```

```
{
	"userId": "silverain" (string)
}
```

- **Response Data** `200`

```
{
	"userId": 회원 ID, (string)
	"password": 회원 비밀번호, (string)
	"name": 회원 이름, (string)
	"gender": 회원 성별, (string)
	"age": 회원 나이, (int)
	"height": 회원 키, (fraction)
	"weight": 회원 몸무계 (fraction)
}
```

```
{
	"userId": "silverain", (string)
	"password": "gogoring12@", (string)
	"name": "이은비", (string)
	"gender": "female", (string)
	"age": 23, (int)
	"height": 160, (fraction)
	"weight": 50 (fraction)
}
```

## <개인정보 수정>
```
PUT /profile/edit/?id
```

- **Request Data**

```
{
	"userId": 회원 ID, (string)
	"password": 회원 비밀번호, (string)
	"age": 회원 나이, (int)
	"height": 회원 키, (fraction)
}
```

```
{
	"userId": "ekdldkaa", (string)
	"password": "qwer1234!", (string)
	"age": 24, (int)
	"height": 170, (fraction)
}
```

- **Response Data `204`**
    
    없음
    

# 운동기록

## <기록 조회>
```
GET /exercise
```
- Request Data

```
{
   "date": 운동 날짜, (string)
}
```

```
{
   "date": "2023-02-15", (string)
}
```

- Response Data `200`

```
[
	{
		"part" : 운동부위, (string)
		"exerName" : 운동명, (string)
		"setNum" : 세트수, (int)
	},
	...
]
```

```
[
	{
		"part" : "하체", (string)
		"exerName" : "스쿼트", (string)
		"setNum" : 2, (int)
	},
	...
]
```

## <기록 작성>
```
POST /exercise/create/?id/?date
```

- Request Data

```
{
    "part" : 운동부위, (string)
    "exerName" : 운동명, (string)
    "setNum" : 세트수, (int)
}
```

```
{
    "part" : "하체", (string)
    "exerName" : "스쿼트", (string)
    "setNum" : 2, (int) 
}
```

- Response Data `201`

없음

# 식단기록

## <기록 조회>
```
GET /diet
```

- Request Data

```
{
   "date": 식단 날짜, (string)
}
```

```
{
   "date": "2023-02-15", (string)
}
```

- Response Data `200`

```
[
	{
		"time" : 식단시간, (string)
		"dietName" : 음식명, (string)
		"gram" : 그램수 (int)
	},
	...
]
```

```
[
	{
		"time" : "breakfast", (string)
		"dietName" : "egg", (string)
		"gram" : 50 (int)
	},
	...
]
```

## <기록 작성>
```
POST /diet/create/?id/?date
```

- Request Data

```
{
	"time" : 식단시간, (string)
	"dietName" : 음식명, (string)
	"gram" : 그램수 (int)
}
```

```
{
	"time" : "breakfast", (string)
	"dietName" : "egg", (string)
	"gram" : 50 (int)
}
```

- Response Data `201`

없음