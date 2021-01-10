# POST `url/api/login/`

### Descrição

Rota para realizar o LOGIN na aplicação. Lembrando que esta aplicação utiliza uma Autenticação JWT (Json Web Token). Abaixo, é mostrado aonde é inserido o TOKEN de Autenticação no **POSTMAN**

![image](https://user-images.githubusercontent.com/53804505/104120361-ff250680-5314-11eb-8a06-c44d425b2336.png)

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