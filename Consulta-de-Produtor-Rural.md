A consulta de produto oferece ao usuário 2 serviços para obter as informações, os quais são:

### URLs

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/todos

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/produtor?idProdutor=5

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/cpf?cpf=00000000000

## Parâmetros

- `idProdutor`: ID do Produtor Rural.
- `cpf`: CPF/CNPJ do Produtor Rural.

### Retorno
- `idProdutorRural` (Integer) ID do produtor rural
- `nomeMunicipio` (String) Municipio
- `nomeEstado` (String) Estado
- `nome` (String) Nome
- `cpfCnpj` (String) CPF/CNPJ
- `telefone` (String) Telefone
- `endereco` (String) Endereço
- `localAplicacao` (String) Local de aplicação
- `unidRecebimento` (String) Unidade de recebimento
- `dataCadastro` (Date) Data do cadastro
- `dataAtualizacao` (Date) Data de atualização

### Exemplos
- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/todos
```json
[
   {
      "idProdutorRural":1,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste"
   },
   {
      "idProdutorRural":2,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Fernando teste produtor",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":3,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Fernando teste produtor",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":4,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"produtor rural marcos freitas teste",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":5,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"produtor rural marcos freitas teste",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":6,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"produtor rural marcos freitas teste",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":7,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Fernando teste produtor",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":8,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"AGRICULTOR MARCOS TESTE",
      "cpfCnpj":"12345678910",
      "telefone":"4789998877",
      "endereco":"ESTRADA DAS PALMEIRAS S/N",
      "localAplicacao":"FAZENDA REI DO GADO",
      "unidRecebimento":"UNIDADE DE RECEBIMENTO DE EMBALAGENS TESTE",
      "dataCadastro":"2016-05-30",
      "dataAtualizacao":"2016-05-30"
   },
   {
      "idProdutorRural":9,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"AGRICULTOR 4 TESTE",
      "cpfCnpj":"12344444444",
      "telefone":"444444555454",
      "endereco":"Rua 44",
      "localAplicacao":"FAZENDA QUATRO",
      "unidRecebimento":"UNIDADE DE RECEBIMENTO QUATRO BARRAS",
      "dataCadastro":"2016-06-01",
      "dataAtualizacao":"2016-06-01"
   },
   {
      "idProdutorRural":10,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"josé Teste agricultor",
      "cpfCnpj":"55555555555",
      "telefone":"555555555",
      "endereco":"Estrada Teste km 5",
      "localAplicacao":"Fazenda Cinco",
      "unidRecebimento":"",
      "dataCadastro":"2016-06-04",
      "dataAtualizacao":"2016-06-04"
   },
   {
      "idProdutorRural":11,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Produtor",
      "cpfCnpj":"00000000000",
      "telefone":"00000000",
      "endereco":"Rua testes",
      "localAplicacao":"Fazenda",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":12,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Joao",
      "cpfCnpj":"0000000",
      "telefone":"000000",
      "endereco":"teste",
      "localAplicacao":"Fazenda",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":13,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste",
      "cpfCnpj":"000.000.000-00",
      "telefone":"452587692",
      "endereco":"Teste",
      "localAplicacao":"fazenda",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":15,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste",
      "cpfCnpj":"000.000.000-00",
      "telefone":"452587692",
      "endereco":"Teste",
      "localAplicacao":"1",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":17,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste",
      "cpfCnpj":"000.000.000-00",
      "telefone":"452587692",
      "endereco":"Teste",
      "localAplicacao":"Fazenda",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   },
   {
      "idProdutorRural":18,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste",
      "cpfCnpj":"000.000.000-00",
      "telefone":"452587692",
      "endereco":"Teste",
      "localAplicacao":"Fazenda",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   }
]
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/produtor?idProdutor=1
```json
[
   {
      "idProdutorRural":5,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"produtor rural marcos freitas teste",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   }
]
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produtor/consultar/cpf?cpf=00000000000
```json
[
   {
      "idProdutorRural":5,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"produtor rural marcos freitas teste",
      "cpfCnpj":"000000",
      "telefone":"000000",
      "endereco":"Rua teste",
      "localAplicacao":"fazenda teste",
      "unidRecebimento":"un",
      "dataCadastro":"2016-05-09",
      "dataAtualizacao":"2016-05-09"
   }
]
```