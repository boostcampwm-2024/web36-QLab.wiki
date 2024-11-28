## API 명세서

[API 명세서](http://223.130.155.9/api/api-docs)

## API 설계

### SHELL
| Name | HTTP | URI |
|----------|----------|----------|
| [쉘 전체 조회](https://www.notion.so/13062570e7c480029d66cde000ffa485?pvs=4)  | `GET`   | /api/shells  |
|[쉘 조회](https://www.notion.so/13e62570e7c480fdb8ebe91216bad245?pvs=4)| `GET` | /api/shells/:shell-id|
|  [쉘 삭제](https://www.notion.so/604af9f7356c473dba436bbc360aff94?pvs=4)  | `DELETE`   | /api/shells/:shell-id   |
| [쉘 쿼리 수정](https://www.notion.so/13062570e7c4800d9b2bf7ddb955dece?pvs=4)  | `PUT`   | /api/shells/:shell-id  |
| [쉘 추가](https://www.notion.so/13062570e7c4804e9777f26cd1fb41b3?pvs=4)  | `POST`   | /api/shells  |

<br>

### QUERY

| Name | HTTP | URI |
|----------|----------|----------|
| [쿼리 실행](https://www.notion.so/0e79baf994164c709d0a0e8cf6ae74fe?pvs=4)  | `POST`   | /api/shells/:shell-id/execute  |

<br>

### TABLE

| Name | HTTP | URI |
|----------|----------|----------|
| [테이블 전체 조회](https://www.notion.so/13062570e7c4801985dec166d29a8517?pvs=4)  | `GET`   | /api/tables  |
| [테이블 조회](https://www.notion.so/14162570e7c4806aa5f7f8bc2b5d9f36?pvs=4)  | `GET`   | /api/tables/:tableName  |

<br>

### RECORD
| Name | HTTP | URI |
|----------|----------|----------|
| [랜덤 레코드 삽입](https://www.notion.so/14162570e7c480b596f0c036a6b0808e?pvs=4)  | `POST`   | /api/record |

<br>

### USAGE
| Name | HTTP | URI |
|----------|----------|----------|
| [사용량 조회](https://www.notion.so/14862570e7c48082a818f4abbc040353?pvs=4)  | `GET`   | /api/usage |

<br>


## response format

- 정상

```jsx
{
  "status": true,
  "data": {
    "id": 123,
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  "message": "Request processed successfully"
}

```

- 에러

```jsx
{
  "status": false,
  "error": {
    "code": 404,
    "message": "Resource not found"
  }
}
```
