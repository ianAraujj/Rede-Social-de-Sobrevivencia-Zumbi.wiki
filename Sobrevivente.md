# PUT `url/api/sobrevivente/`

### Descrição

Rota para atualizar a Localização atual do Sobrevivente.

### Parâmetros:

1. Token de Autenticação

Para o Sobrevivente atualizar seu local atual, é necessário informar o TOKEN de autenticação.

2. BODY:

* **"latitude"**: É uma STRING

* **"longitude"**: É uma STRING

### Exemplo:

```

{

    "latitude": "102°",

    "longitude": "5°"

}
```

# GET `url/api/sobrevivente/`

### Descrição

Rota para Listar os Sobreviventes Cadastrados.

### RESPOSTA:

[TENTE AQUI](https://zssn-teste.herokuapp.com/api/sobrevivente/)

```
[
    {
        "id": 2,
        "usuario": {
            "username": "Cris"
        },
        "nome": "Cris",
        "idade": 14,
        "sexo": "Masculino",
        "ultimo_local": {
            "id": 2,
            "latitude": "15°",
            "longitude": "180°"
        }
    },
    {
        "id": 3,
        "usuario": {
            "username": "Tonia"
        },
        "nome": "Tonia",
        "idade": 7,
        "sexo": "Feminino",
        "ultimo_local": {
            "id": 3,
            "latitude": "230°",
            "longitude": "40°"
        }
    },
    {
        "id": 4,
        "usuario": {
            "username": "Julius"
        },
        "nome": "Julius",
        "idade": 40,
        "sexo": "Masculino",
        "ultimo_local": {
            "id": 1,
            "latitude": "78°",
            "longitude": "100°"
        }
    },
    {
        "id": 5,
        "usuario": {
            "username": "Greg"
        },
        "nome": "Greg",
        "idade": 11,
        "sexo": "Masculino",
        "ultimo_local": {
            "id": 2,
            "latitude": "15°",
            "longitude": "180°"
        }
    },
    {
        "id": 6,
        "usuario": {
            "username": "Rochelle"
        },
        "nome": "Rochelle",
        "idade": 37,
        "sexo": "Feminino",
        "ultimo_local": {
            "id": 3,
            "latitude": "230°",
            "longitude": "40°"
        }
    },
    {
        "id": 1,
        "usuario": {
            "username": "Maicon"
        },
        "nome": "Maicon",
        "idade": 20,
        "sexo": "Masculino",
        "ultimo_local": {
            "id": 1,
            "latitude": "78°",
            "longitude": "100°"
        }
    },
    {
        "id": 7,
        "usuario": {
            "username": "postman_test"
        },
        "nome": "Cliente Postman",
        "idade": 33,
        "sexo": "Masculino",
        "ultimo_local": {
            "id": 4,
            "latitude": "13°",
            "longitude": "17°"
        }
    }
]
```
