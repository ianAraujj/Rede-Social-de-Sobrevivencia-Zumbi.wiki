# POST `url/api/cadastrar/`

### Descrição

Rota para cadastrar um novo Sobrevivente.

### Parâmetros:

#### BODY:

* **"username"**: Único para cada sobrevivente, é necessário para realizar o LOGIN na Aplicação Futuramente. Este valor pode conter apenas letras, números e os seguintes caracteres @/./+/-/_.

* **"password"**

* **"nome"**

* **"idade"**

* **"sexo"**: Valores possíveis: "Masculino" ou " Feminino"

* **"ultimo_local"**: contém a latitude e a longitude atual do Sobrevivente.

* **"latitude"**: É uma STRING

* **"longitude"**: É uma STRING

* **"recursos"**: Este campo é um ARRAY de elementos. Cada elemento dentro de **recursos** deve conter os campos "item" e "quantidade". Mais detalhes no exemplo abaixo.

* **"item"**: É o nome do Item. Lembrando que os Itens devem ser cadastrados antes do cadastro de Sobreviventes

* **"quantidade"**: É a quantidade informada do item que o Sobrevivente contém.

### Exemplo:

```

{

    "username": "postman_client_test",

    "password": "12345",

    "nome": "Postman",

    "idade": 33,

    "sexo": "Masculino",

    "ultimo_local": {

        "latitude": "13°",

        "longitude": "17°"

    },

    "recursos": [

        {

            "item": "Agua", 

            "quantidade": 7

        },

        {

            "item": "Bateria", 

            "quantidade": 2

        }

    ]

}

```
