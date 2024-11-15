## API 명세서

[API 명세서](http://223.130.155.9/api/api-docs)

## API 설계

| Name | HTTP | URI |
|----------|----------|----------|
| [쉘 전체 가져오기](https://github.com/boostcampwm-2024/web36-QLab/wiki/%EC%89%98-%EC%A0%84%EC%B2%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)  | `GET`   | /api/shells  |
|  [쉘 삭제](https://github.com/boostcampwm-2024/web36-QLab/wiki/%EC%89%98-%EC%82%AD%EC%A0%9C)  | `DELETE`   | /api/shells/:shell-id   |
| [쉘 쿼리 수정](https://github.com/boostcampwm-2024/web36-QLab/wiki/%EC%89%98-%EC%BF%BC%EB%A6%AC-%EC%88%98%EC%A0%95)  | `PUT`   | /api/shells/:shell-id  |
| [쉘 추가](https://github.com/boostcampwm-2024/web36-QLab/wiki/%EC%89%98-%EC%B6%94%EA%B0%80)  | `POST`   | /api/shells  |

<br>

### QUERY

| Name | HTTP | URI |
|----------|----------|----------|
| [쿼리 실행](https://github.com/boostcampwm-2024/web36-QLab/wiki/%EC%BF%BC%EB%A6%AC-%EC%8B%A4%ED%96%89)  | `POST`   | /api/shells/execute  |

<br>

### ERD

| Name | HTTP | URI |
|----------|----------|----------|
| [ERD 가져오기](https://github.com/boostcampwm-2024/web36-QLab/wiki/ERD-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)  | `GET`   | /api/erd  |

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