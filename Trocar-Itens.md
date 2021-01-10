# POST `url/api/recursos/trocar/`

### Descrição

Rota em que dois Sobreviventes podem trocar Itens entre si. Lembrando que deve existir uma igualdade de pontos entre os Recursos para a Troca ser Realizada.

### Parâmetros:

**1. BODY:**

* **"sobrevivente_1"**: Campo na qual contém o **id** do Sobrevivente 1 e também os **recursos** na qual o Sobrevivente 1 quer trocar.

* **"sobrevivente_2"**: Campo na qual contém o **id** do Sobrevivente 2 e também os **recursos** na qual o Sobrevivente 2 quer trocar.

* **"id"**: É um número INTEIRO que representa o ID (Identificador) do Sobrevivente 

* **"recursos"**: Este campo é um ARRAY de elementos. Cada elemento dentro de **recursos** deve conter os campos "item" e "quantidade".

* **"item"**: É o nome do Item. Lembrando que o Item informado deve estar cadastrado no Sistema.

* **"quantidade"**: É a quantidade informada do item que o Sobrevivente contém.

### Exemplo de Requisição:

```
{
    "sobrevivente_1":{
        "id": 3,
        "recursos":[
            {
                "item": "Medicacao",
                "quantidade": 2
            },
            {
                "item": "Alimentacao",
                "quantidade": 2
            }
        ]
    },
    "sobrevivente_2":{
        "id": 6,
        "recursos":[
            {
                "item": "Bateria",
                "quantidade": 10
            }
        ]
    }
}

```
