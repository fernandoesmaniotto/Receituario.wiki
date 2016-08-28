A API do Receituário oferece um serviço para consultar todas as Receitas.

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/consultar/receitas

### Retorno

- `idReceita` (Integer): ID da Receita.
- `numeroReceita` (Integer): Número da Receita emitida.
- `idProdutorRural` (Integer): ID do Produtor Rural
- `nomeProdutorRural` (String): Nome do Produtor Rural
- `idAgronomo` (Integer): ID do agrônomo
- `nomeAgronomo` (String): Nome do agrônomo
- `latitude` (Decimal): Latitude
- `longitude` (Decimal): Longitude
- `dataEmissao` (Date): Data de emissão da Receita
- `tipoRegistro` (String): Tipo do registro
- `dataCadastro` (Date): Data do cadastro     

```json
[
  {
      "idReceita":17,
      "numeroReceita": 501,
      "idProdutorRural":9,
      "nomeProdutorRural":"AGRICULTOR 4 TESTE",
      "idAgronomo":8,
      "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",
      "latitude":444100,
      "longitude":444100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":18,
      "numeroReceita": 501,
      "idProdutorRural":9,
      "nomeProdutorRural":"AGRICULTOR 4 TESTE",
      "idAgronomo":8,
      "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",
      "latitude":444100,
      "longitude":444100,
      "dataCadastro":"2016-06-01"
   },
   {
      "idReceita":19,
      "numeroReceita": 501,
      "idProdutorRural":9,
      "nomeProdutorRural":"AGRICULTOR 4 TESTE",
      "idAgronomo":8,
      "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",
      "latitude":444100,
      "longitude":444100,
      "dataCadastro":"2016-06-01",
      "dataAtualizacao":"2016-06-01"
   },
   {
      "idReceita":20,
      "numeroReceita": 501,
      "idProdutorRural":9,
      "nomeProdutorRural":"AGRICULTOR 4 TESTE",
      "idAgronomo":8,
      "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",
      "latitude":444100,
      "longitude":444100,
      "dataCadastro":"2016-06-01",
      "dataAtualizacao":"2016-06-06"
   },
   {
      "idReceita":21,
      "numeroReceita": 501,
      "idProdutorRural":10,
      "nomeProdutorRural":"josé Teste agricultor",
      "idAgronomo":9,
      "nomeAgronomo":"Agrônomo Marcos Teste",
      "latitude":500,
      "longitude":500,
      "dataCadastro":"2016-06-04",
      "dataAtualizacao":"2016-06-04"
   },
   {
      "idReceita":22,
      "numeroReceita": 501,
      "idProdutorRural":10,
      "nomeProdutorRural":"josé Teste agricultor",
      "idAgronomo":9,
      "nomeAgronomo":"Agrônomo Marcos Teste",
      "latitude":111100,
      "longitude":111100,
      "dataCadastro":"2016-05-13"
   },  
   {
      "idReceita":27,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":28,
      "numeroReceita": 501,
      "idProdutorRural":10,
      "nomeProdutorRural":"josé Teste agricultor",
      "idAgronomo":9,
      "nomeAgronomo":"Agrônomo Marcos Teste",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":29,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":30,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":31,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":32,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   },
   {
      "idReceita":33,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
   }
]

```
