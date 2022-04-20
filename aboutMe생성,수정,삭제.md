## ABOUT ME 생성,수정,삭제
| 메소드 | 경로    | 설명   |
| ------ | ------- | ------ |
| POST | /aboutMe | aboutMe 생성 |
| PUT  | /aboutMe | aboutMe 수정 |
| DELETE  | /aboutMe | aboutMe 삭제 |

## 1. ABOUT ME 생성
### 요청 헤더
```
Content-Type: application/json
Header: jwt token
```

### 요청 바디

```json
{
    "content": "백과사전1",
}
```

### 응답 바디

#### SUCCESS : ABOUT ME 생성 성공
```json
{
    "status": 200,
    "success": true,
    "message": "사용자 ABOUT ME 생성 성공"
}
```

## 2. ABOUT ME 수정
### 요청 헤더
```
Content-Type: application/json
Header: jwt token
```

### 요청 바디

```json
{
    "usrChrDictIdx": 1, => aboutMe 내용 인덱스
    "content": "백과사전 수정"
}
```

### 응답 바디

#### SUCCESS : ABOUT ME 수정 성공
```json
{
    "status": 200,
    "success": true,
    "message": "사용자 ABOUT ME 수정 성공"
}
```

## 3. ABOUT ME 삭제
### 요청 헤더
```
Content-Type: application/json
Header: jwt token
```

### 요청 바디

```json
{
    "usrChrDictIdx": 1, => aboutMe 내용 인덱스
}
```

### 응답 바디

#### SUCCESS : ABOUT ME 삭제 성공
```json
{
    "status": 200,
    "success": true,
    "message": "사용자 ABOUT ME 삭제 성공"
}
```
------