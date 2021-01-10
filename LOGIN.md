# POST `url/api/login/`

### Descrição

Rota para realizar o LOGIN na aplicação. Lembrando que esta aplicação utiliza uma Autenticação JWT (Json Web Token).

### Parâmetros:

#### BODY:

* **"username"**: Username do Sobrevivente.

* **"password"**: Senha

### Exemplo:

```

{

    "username": "admin",

    "password": "admin"

}

```

### Resposta:

```

{

    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3LCJ1c2VybmFtZSI6ImFkbWluIiwiZXhwIjoxNjEzNzI5NjAxLCJlbWFpbCI6IiIsIm9yaWdfaWF0IjoxNjEwMjczNjAxfQ.eM_1amZeIMHuiARYLqZ-fC7xCHCv64tWVxMy8jnj8IY"

}

```