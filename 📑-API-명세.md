# 코인봇 매니저 API 명세
_version 0.1.0_

## 코인봇 매니저 엔드포인트 REST API

- 포맷: .json
- message에 Status에 작성된 내용이 포함됨

## 아직 못정한 사항

- 토큰 만료는 어떤 응답을 ?, Refresh 토큰 발급만을 위한 end point를 만드는 것이 좋을지?
- 코인봇의 정보수정, 삭제와 상태관리,의 api를 분리하는게 좋을지 ?
- 자산을 어떤식으로 응답할지 못정했음(토의 필요)

## API 목록

### 회원 관리

- 회원가입
- 로그인/회원 기본 정보 확인
- 회원 기본 정보 수정
- 회원 탈퇴

### 거래소 관리

- 거래소 API 및 IP 확인
- 거래소 API 재승인
- 거래소 API 삭제
- 자산 정보 확인(확인필요)

### 코인봇 관리

- 코인봇 요약 정보
- 코인봇 생성
- 코인봇 상태 변경
- 코인봇 수정
- 코인봇 삭제
- 코인봇 상세(논의필요)

### 알고리즘(확인필요)

## 회원 관리

### 회원가입(Local)

- Request

```json
URL
	- POST: /api/v1/user

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}

BODY
{
	"id": "terec@naver.com", //이메일
	"password": "비밀번호",
	"name": "김민기", //본인 실명
	"nickname": "닉네임",
	"image": "./profile_image/terec@naver.com.jpg" 
	//프로필 이미지 url,프론트엔드 인스턴스 내에 저장 or s3?, nullable
}
			
```

- Response

```json
STATUS
	- 201: 생성됨
	- 400: 잘못된 request body
	- 401: 토큰 오류
	- 409: 이미 등록된 사용자
```

### 로그인/회원 기본 정보 확인

- Request

```json
URL
	- GET: /api/v1/user

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
	-
```

- Response

```json
STATUS
	- 200: 성공
	- 401: 토큰 오류

BODY
{
	"id": "terec@naver.com", //이메일
	"password": "비밀번호",
	"name": "김민기", //본인 실명
	"nickname": "닉네임",
	"image": "./profile_image/terec@naver.com.jpg" 
	//프로필 이미지 url,프론트엔드 인스턴스 내에 저장 or s3?, nullable
}
```

### 회원 기본 정보 수정(OAuth 가입시 추가요청)

- Request

```json
URL
	- PUT: /api/v1/user/

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}

BODY
{
	"id": "terec@naver.com", //이메일
	"password": "비밀번호",
	"name": "김민기", //본인 실명
	"nickname": "닉네임",
	"image": "./profile_image/terec@naver.com.jpg" 
	//프로필 이미지 url,프론트엔드 인스턴스 내에 저장 or s3?, nullable
}
		
```

- Response

```json
STATUS
	- 200: 성공
	- 401: 토큰 오류
	- 429: 하루 동안 수정할 수 있는 회수 초과
```

### 회원 탈퇴

- Request

```json
URL
	- DELETE: /api/v1/user/

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}

BODY
{
	"id": "terec@naver.com", //이메일
```

- Response

```json
STATUS
	- 200: 삭제됨
	- 401: 토큰 오류
	- 403: 토큰/id 불일치
	- 404: 없는 계정
```

## 거래소 관리

### 거래소 API 및 IP 확인

- Request

```json
URL
	- GET: /api/v1/user/exchange

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
	-
```

- Response

```json
STATUS
	- 200: 성공
	- 401: 토큰 오류

BODY
[
	{
		"id": "1",
		"ip": "111.111.111.111" // 사용자가 거래소에 등록해야할 코인봇 IP
		"exchangeMarket": "업비트" //거래소 명
		"status": "ok"   //접근 가능한 거래소 api인지, 가능하면 "ok", 불가능 시 "unavailable"
	},
	{}...
]

	
```

### 거래소 API 재승인

- request

```json
URL
	- POST: /api/v1/user/exchange/{id}
//id: 접근 가능 여부를 다시 확인할 사용자/거래소 id

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{}
```

- response

```json
STATUS
	- 200: 확인성공, "status"가 "ok"로 변경
	- 202: 요청을 받았으나 재인증 실패, "status"는 "unavaiable"
	- 429: 해당 요청을 한 후 쿨타임이 돌기 전에 다시 요청한 경우
	- 401: 토큰 오류
```

### 거래소 삭제

- request

```json
URL
	- DELETE: /api/v1/user/exchange/{id}
//id: 접근 가능 여부를 다시 확인할 사용자/거래소 id

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{}
```

- response

```json
STATUS
	- 200: 삭제 성공
	- 401: 토큰 오류
```

## 코인봇 관리

### 코인봇 요약 페이지

- Request

```json
URL
	- GET: /api/v1/coinbot/summary?status=all&page=1
//status = 상태 필터
//page = 페이지
HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
	-
```

- Response

```json
STATUS
	- 200: 성공
	- 400: 파라미터 오류
	- 401: 토큰 오류

BODY
[
  {
    "id": "1",
    "name": "coin-bot-1",
    "algorithm": "algorithm1",
    "earningRate": "10",
    "market": "KRW-BTC",
    "koreanName": "비트코인",
    "startTime": "2021-12-20 04:11:51",
    "status": "running"
  },
  {
    "id": "2",
    "name": "coin-bot-2",
    "algorithm": "algorithm2",
    "earningRate": "-12.8",
    "market": "KRW-BTC",
    "koreanName": "비트코인",
    "startTime": null,
    "status": "paused"
  },
  {
    "id": "3",
    "name": "coin-bot-3",
    "algorithm": "algorithm3",
    "earningRate": "26.4",
    "market": "KRW-BTC",
    "koreanName": "비트코인",
    "startTime": "2021-12-26 22:00:52",
    "status": "preparing"
  },
  {
    "id": "4",
    "name": "coin-bot-4",
    "algorithm": "algorithm4",
    "earningRate": "-6.1",
    "market": "KRW-BTC",
    "koreanName": "비트코인",
    "startTime": "2021-12-26 15:12:09",
    "status": "trading"
  }
]
```

### 사용 가능한 마켓(종목) 리스트

- pageble 해야하는지
- request

```json
URL
	- GET: /api/v1/market/list
//status = 상태 필터
//page = 페이지
HEADER
	- 
BODY
	-
```

- response

```json
STATUS
 - 200: 성공
 

BODY
[
  {
    "market": "KRW-BTC",
    "koreanName": "비트코인",
    "englishName": "Bitcoin"
  },
  {
    "market": "KRW-ETH",
    "koreanName": "이더리움",
    "englishName": "Ethereum"
  },
  {
    "market": "BTC-LTC",
    "koreanName": "라이트코인",
    "englishName": "Litecoin"
  },
  {
    "market": "BTC-XRP",
    "koreanName": "리플",
    "englishName": "Ripple"
  },
]
```

### 코인봇 생성

- request

```json
URL
	- POST: /api/v1/coinbot

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{
  "name": "coin-bot-3",
  "algorithm": "algorithm3",
  "market": "KRW-BTC",
	"maxAmount": "2000000" //최대 보유 코인 가격
  "begintTime": "2021-12-23 12:00:00",
  "finishTime": "2021-12-26 22:00:52",
//동작 시작 시간
	"timePeriodList": 
	[
		{
			"startDate": "monday" //주기 시작 요일
			"startTime": "11:00"  //주기 시작 시간 (HH:MM)
			"endDate": "monday"   //주기 끝 요일
			"endTime": "23:00"    //주기 끝 날짜
		},
		{},..
	]
}
```

- response

```json
STATUS
	- 201: 생성됨
	- 400: BODY 형식 오류, 존재하지 않는 코인, 알고리즘.. 등
	- 403: 거래 가능한 계좌가 없음
	- 409: 사용자에게 같은 이름의 봇이 있음
	- 401: 토큰 오류
```

### 코인봇 상태 관리

- 코인봇 id의 노출을 최소화하기 위해 body에 담기
- request

```json
URL
	- PUT: /api/v1/coinbot/status
HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{
	"id": "1" // 코인봇 아이디
	"status": "running"
}
```

- response

```json
STATUS
	- 200: 성공
	- 400: 잘못된 상태정보
	- 401: 권한 없음
	- 404: 없는 id
	- 428: 현재 종목등의 상세 내용을 변경할 수 없는 상태
```

### 코인봇 수정

- 수정 때마다 모든 정보가 포함되어야하는지 ? or 수정할 정보만 가져야하는지
- request

```json
URL
	- PUT: /api/v1/coinbot

HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{
	"id": "1",
  "name": "coin-bot-3",
  "algorithm": "algorithm3",
  "market": "KRW-BTC",
	"maxAmount": "2000000" //최대 보유 코인 가격
  "begintTime": "2021-12-23 12:00:00",
  "finishTime": "2021-12-26 22:00:52",
//동작 시작 시간
	"timePeriodList": 
	[
		{
			"startDate": "monday" //주기 시작 요일
			"startTime": "11:00"  //주기 시작 시간 (HH:MM)
			"endDate": "monday"   //주기 끝 요일
			"endTime": "23:00"    //주기 끝 날짜
		},
		{},..
	]
}
```

- response

```json
STATUS
	- 200: 수정됨
	- 400: BODY 형식 오류, 존재하지 않는 코인, 알고리즘.. 등
	- 401: 토큰 오류
	- 403: 거래 가능한 계좌가 없음
	- 404: 없는 ID
	- 409: 사용자에게 같은 이름의 봇이 있음
	- 428: 현재 종목등의 상세 내용을 변경할 수 없는 상태
```

### 코인봇 삭제

- request

```json
URL
	- DELETE: /api/v1/coinbot
HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
BODY
{
	"id": "1" // 코인봇 아이디
}
```

- response

```json
STATUS
	- 200: 성공
	- 400: 잘못된 상태정보
	- 401: 토큰 오류
	- 404: 없는 id
	- 428: 현재 삭제가 불가능한 상태
```

### 코인봇 상세

- request

```json
URL
	- GET: /api/v1/coinbot/{id}
HEADER
{ 
	"Authorization": "Bearer xxxx" //access 토큰 
}
```

- response (논의 필요)