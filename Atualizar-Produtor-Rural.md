A API do Receituário Agronômico oferece um serviço para atualização do Produtor Rural na base de dados do Receituário.

<!--
## POST Produtor Rural
-->

### URLs

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/produtor/atualizar?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProdutorRural` (Integer) (__obrigatório__): ID do Produtor Rural
- `ibge` (Integer): Código IBGE do município.
- `nome` (String): Nome do produtor rural.
- `cpfCnpj` (String): CPF ou CNPJ do produtor.
- `telefone` (String): Telefone do produtor rural.
- `endereco` (String): Endereço do produtor rural.
- `localAplicacao` (String): Local de aplicação do produto (Fazenda).
- `unidRecebimento` (String): Local para recebimento de embalagens de agrotóxicos.
- `dataCadastro` (Date): Data de cadastro - padrão yyyy-MM-dd;
- `dataAtualizacao` (Date): Data de atualização - padrão yyyy-MM-dd;

### Exemplo

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/produtor/atualizar?chave=123

Content-Type: application/json

```json
{
   "municipio":{
      "ibge":1100023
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