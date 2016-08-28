A API do Receituário Agronômico oferece um serviço para cadastrar a Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Receita
-->

### URLs

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/inserir

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
- `idProdutorRural` (Integer) (__obrigatório__): ID do produtor rural cadastrado.
- `idAgronomo` (Integer) (__obrigatório__): ID do agrônomo cadastrado.
- `numeroReceita` (Integer) (__obrigatório__): Valor do número da Receita, pode ser usado o número da nota fiscal emitida.
- `latitude` (Decimal): Valor da latitude da fazenda.
- `longitude` (Decimal): Valor da longitude da fazenda.
- `dataEmissao` (Date): Data da emissão da receita.  
- `dataCadastro` (Date): Data do cadastro da Receita.
- `dataAtualizacao` (Date): Data de atualização da Receita.

### Exemplo

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/inserir
```json
{
   "produtorRural":{
      "idProdutorRural":2
   },
   "agronomo":{
      "idAgronomo":7
   },
   "numeroReceita": 501,
   "latitude":100,
   "longitude":100,
   "dataEmissao":"",
   "dataCadastro":"2016-05-14",
   "dataAtualizacao":""
}
```

### Retorno

- `idReceita` (Integer): ID da Receita.
- `dataCadastro` (Date): Data do cadastro.
- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "idReceita": 13,
    "dataCadastro": "2016-05-13",
    "mensagem": "Cabeçalho da receita inserido!"
  }
}
```