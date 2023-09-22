```mermaid
erDiagram

users||--o{ todos: ""

users {
  integer user_id PK
  string name
  string email
　　　　string password
  string remember_token
  datetime email_verified_at
  datetime created_at
  datetime updated_at
}

todos {
  integer todo_id PK
  string title
  datetime created_at
  datetime updated_at
  integer user_id FK
}
```


