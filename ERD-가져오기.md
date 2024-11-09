### 설명
- 현재 테이블 상태를 보여준다.

<br>

### Response

```json
{
   "tables" : [
      {
         "name" : "tableName",
         "columns" : [
            {
               "name" : "columnName",
               "type" : "columnType",
               "constraint" : ["PK","FK","Unique","Index","Not NULL"] // 사용 가능한 제약 조건 예시
               "join" : {
                  "table": "relatedTableName",
                  "column": "relatedColumnName"
               }
            }
         ]
      } 
   ]   
}
```

<br>

**머메이드 ERD 문법**

```
erDiagram
    USER {
        int id PK
        varchar name "User's name"
        varchar email "User's email"
    }
    
    POST {
        int id PK
        varchar title "Title of the post"
        text content "Content of the post"
        int user_id FK "Foreign key to USER"
    }
    
    COMMENT {
        int id PK
        text content "Comment content"
        int post_id FK "Foreign key to POST"
    }
    
    USER ||--o| POST : "creates"
    POST ||--|{ COMMENT : "has"

```