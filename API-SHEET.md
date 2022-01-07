# 회원등록

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | api/users/register | 회원등록   |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 바디

```json
{
    "userId": 12345678,
    "name": "박현준"
}
```

### 응답 바디

#### 회원등록 성공
```json
{
    "ok": true,
    "userInfo": {
        "userId": 12345678,
        "nickName": "박현준",
        "_id": "61d79f708530cf9379d13a13",
        "__v": 0
    }
}
```

#### 회원등록 실패

```json
{
    "ok": false,
    "err": {
        ...
    }
}
```
------

# 회원조회 by userId

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | api/users/user | 회원조회   |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 파라미터

`user_id=12345678`

### 응답 바디

#### 회원조회 성공
```json
{
    "ok": true,
    "user": {
        "_id": "61d79f708530cf9379d13a13",
        "userId": 12345678,
        "nickName": "박현준",
        "__v": 0
    }
}
```
------