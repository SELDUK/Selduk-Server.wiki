## ABOUT ME 생성,수정,삭제
| 메소드 | 경로    | 설명   |
| ------ | ------- | ------ |
| POST | /aboutMe | aboutMe 생성 |
| PUT  | /aboutMe | aboutMe 수정 |
| DELETE  | /aboutMe | aboutMe 삭제 |

## 1. ABOUT ME 생성
### 요청 파라미터
```
PARAMETER : usrChrIdx = 캐릭터 인덱스

ex) /character/1/comment
```

### 요청 헤더
```
Content-Type: application/json
Header: jwt token
```

### 요청 바디

```json
{
    "comment": "칭찬1",
    "tag": ["태그1-1", "태그1-2"]
}
```

### 응답 바디

#### SUCCESS : 칭찬 생성 성공
```json
{
    "status": 200,
    "success": true,
    "message": "사용자 칭찬 생성 성공"
}
```
------