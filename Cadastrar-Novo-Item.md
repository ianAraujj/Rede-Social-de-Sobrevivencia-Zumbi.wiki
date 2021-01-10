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