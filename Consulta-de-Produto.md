A consulta de produto oferece ao usuário 3 serviços para obter as informações:

### URLs

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/todos

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/nome?nomeProduto=Locker

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/mapa?codigo=14211


## Parâmetros

- `nomeProduto`: Nome do produto que deseja realizar a consulta.
- `codigo`: Código do mapa do produto que deseja realizar a consulta.

### Retorno

- `idProduto` (Integer): Identificador único.
- `nomeProduto` (String): Nome do produto.
- `registroMapa` (String) Registro do mapa é um código do produto único.
- `ativo` (boolean) Se o produto esta ativo.

### Exemplos
- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/todos
```json
{
   "produto":[
      {
         "idProduto":1,
         "nomeProduto":"Locker",
         "registroMapa":"14211",
         "ativo":true
      },
      {
         "idProduto":2,
         "nomeProduto":"Emerald",
         "registroMapa":"12907",
         "ativo":true
      },
      {
         "idProduto":3,
         "nomeProduto":"Galben-M",
         "registroMapa":"4601",
         "ativo":true
      },
      {
         "idProduto":4,
         "nomeProduto":"Galileo XL",
         "registroMapa":"15112",
         "ativo":true
      },
      {
         "idProduto":5,
         "nomeProduto":"Ranman",
         "registroMapa":"5105",
         "ativo":true
      },
      {
         "idProduto":6,
         "nomeProduto":"Rovral",
         "registroMapa":"878600",
         "ativo":true
      },
      {
         "idProduto":7,
         "nomeProduto":"Rovral SC",
         "registroMapa":"2208591",
         "ativo":true
      },
      {
         "idProduto":8,
         "nomeProduto":"Legend 250 SL",
         "registroMapa":"9010",
         "ativo":true
      },
      {
         "idProduto":9,
         "nomeProduto":"Silwet L-77 AG",
         "registroMapa":"2696",
         "ativo":true
      },
      {
         "idProduto":10,
         "nomeProduto":"Strada 50 WG",
         "registroMapa":"9312",
         "ativo":true
      },
      {
         "idProduto":11,
         "nomeProduto":"Capture 400 EC",
         "registroMapa":"3307",
         "ativo":true
      },
      {
         "idProduto":12,
         "nomeProduto":"Furadan 100 GR",
         "registroMapa":"2088591",
         "ativo":true
      },
      {
         "idProduto":13,
         "nomeProduto":"Furadan 350 SC",
         "registroMapa":"538591",
         "ativo":true
      },
      {
         "idProduto":14,
         "nomeProduto":"Fury 200 EW",
         "registroMapa":"7098",
         "ativo":true
      },
      {
         "idProduto":15,
         "nomeProduto":"Fury 400 EC",
         "registroMapa":"10599",
         "ativo":true
      }
   ]
}
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/nome?nomeProduto=Locker
```json
{
   "produto":[
      {
         "idProduto":1,
         "nomeProduto":"Locker",
         "registroMapa":"14211",
         "ativo":true
      }
   ]
}
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/mapa?codigo=14211

```json
{
   "produto":[
      {
         "idProduto":1,
         "nomeProduto":"Locker",
         "registroMapa":"14211",
         "ativo":true
      }
   ]
}
```

