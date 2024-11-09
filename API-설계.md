## API 설계

### ERD

| Name | HTTP | URI |
|----------|----------|----------|
| 쉘 전체 가져오기  | `GET`   | /api/shells  |
| 쉘 삭제   | `DELETE`   | /api/shells/:shell-id   |
| 쉘 쿼리 수정  | `PUT`   | /api/shells/:shell-id  |
| 쉘 추가  | `POST`   | /api/shells  |
| 쉘 테이블 저장 | `POST`   | /api/shells/:shell-id/table  |

<br>

### QUERY

| Name | HTTP | URI |
|----------|----------|----------|
| 쿼리 실행  | `POST`   | /api/shells/execute  |

<br>

### ERD

| Name | HTTP | URI |
|----------|----------|----------|
| ERD 가져오기  | `GET`   | /api/erd  |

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