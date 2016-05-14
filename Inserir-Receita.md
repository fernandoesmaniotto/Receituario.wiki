A API do Receituário Agronômico oferece um serviço para cadastrar a Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir

### Parâmetros
Envie um JSON no corpo da requisição, contendo:


### Exemplo Envio

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir
```json
{
   "produtorRural":{
      "idProdutorRural":2
   },
   "agronomo":{
      "idAgronomo":7
   },
   "latitude":100,
   "longitude":100,
   "dataEmissao":"",
   "idItensReceita":10,
   "tipoRegistro":"S",
   "dataCadastro":"2016-05-14",
   "dataAtualizacao":""
}
```

### Exemplo Retorno

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir

Content-Type: application/json

```json
{
  "sucesso": {
    "idReceita": 13,
    "dataCadastro": "2016-05-13",
    "mensagem": "Cabeçalho da receita inserido!"
  }
}
```