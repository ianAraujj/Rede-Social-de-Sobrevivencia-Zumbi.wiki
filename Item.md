# POST `url/api/item/`

### Descrição

Rota para realizar o cadastro de um novo ITEM.

### Parâmetros:

1. **BODY**:

* **"nome"**: Nome do Item. Exemplo: Agua, Alimentacao. Lembrando não é possível cadastrar dois itens com o mesmo nome. Esse campo é ÚNICO.

* **"pontos"**: Quantidade de Pontos do Item

### Exemplo:

```

{

    "nome": "Agua",

    "pontos": 4

}

```

### Resposta:

```

{

    "id": 1,
    "nome": "Agua",
    "pontos": 4

}

```

# GET `url/api/item/`

### Descrição

Rota para listar os Itens Cadastrados no Sistema

### RESPOSTA:

[TENTE AQUI](https://zssn-teste.herokuapp.com/api/item/)

```

[
    {
        "id": 1,
        "nome": "Agua",
        "pontos": 4
    },
    {
        "id": 2,
        "nome": "Alimentacao",
        "pontos": 3
    },
    {
        "id": 3,
        "nome": "Medicacao",
        "pontos": 2
    },
    {
        "id": 4,
        "nome": "Municao",
        "pontos": 1
    },
    {
        "id": 5,
        "nome": "Bateria",
        "pontos": 1
    }
]

```