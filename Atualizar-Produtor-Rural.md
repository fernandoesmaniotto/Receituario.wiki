A API do Receituário Agronômico oferece um serviço para atualização do Produtor Rural na base de dados do Receituário.

<!--
## POST Produtor Rural
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/produtor/atualizar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProdutorRural` (Integer) (__obrigatório__): ID do Produtor Rural
- `idMunicipio` (Integer) (__obrigatório__): ID do município.
- `idEstado` (Integer) (__obrigatório__): ID do estado.
- `nome` (String) (__obrigatório__): Nome do produtor rural.
- `cpfCnpj` (String) (__obrigatório__): CPF ou CNPJ do produtor.
- `telefone` (String) (__obrigatório__): Telefone do produtor rural.
- `endereco` (String): Endereço do produtor rural.
- `localAplicacao` (String) (__obrigatório__): Local de aplicação do produto (Fazenda).
- `unidRecebimento` (String): Local para recebimento de embalagens de agrotóxicos.
- `dataCadastro` (Date): Data de cadastro - padrão yyyy-MM-dd;
- `dataAtualizacao` (Date): Data de atualização - padrão yyyy-MM-dd;

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/produtor/atualizar

Content-Type: application/json

```json
{
   "municipio":{
      "idMunicipio":1
   },
   "estado":{
      "idEstado":1
   },
   "idProdutorRural": 1,
   "nome":"Fernando teste produtor",
   "cpfCnpj":"000000",
   "telefone":"000000",
   "endereco":"Rua teste",
   "localAplicacao":"fazenda teste",
   "unidRecebimento":"un",
   "dataCadastro":"2016-05-10",
   "dataAtualizacao":"2016-05-10"
}
```

### Retorno

- `idProdutorRural` (Integer): ID do Produtor Rural.
- `dataCadastro` (Date): Data do cadastro.
- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "idProdutorRural": 4,
    "dataCadastro": "2016-05-09",
    "mensagem": "Produtora rural cadastrado com sucesso!"
  }
}
```