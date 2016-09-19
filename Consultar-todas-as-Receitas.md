A API do Receituário oferece um serviço para consultar todas as Receitas.

### URLs

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/receita/consultar/receitas

### Retorno

- `idReceita` (Integer): ID da Receita.
- `idProdutorRural` (Integer): ID do Produtor Rural
- `nomeProdutorRural` (String): Nome do Produtor Rural
- `idAgronomo` (Integer): ID do agrônomo
- `nomeAgronomo` (String): Nome do agrônomo
- `latitude` (Decimal): Latitude
- `longitude` (Decimal): Longitude
- `dataEmissao` (Date): Data de emissão da Receita
- `tipoRegistro` (String): Tipo do registro
- `dataCadastro` (Date): Data do cadastro   
- `ultimaReceita` (Integer): Número da ultima receita emitida.
- `receitaArtDisponivel` (Integer): Quantidade de receita disponível por ART
- `artVinculada` (Integer): ART vincula a receita

```json
[
  {
      "idReceita":17,    
      "idProdutorRural":9,
      "nomeProdutorRural":"AGRICULTOR 4 TESTE",
      "idAgronomo":8,
      "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",
      "latitude":444100,
      "longitude":444100,
      "dataCadastro":"2016-05-13",
      "ultimaReceita": 501,
      "receitaArtDisponivel": 43,
      "artVinculada": "123"
   },   
   {
      "idReceita":33,     
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":7,
      "nomeAgronomo":"AGRÔNOMO MARCOS TESTE",
      "latitude":100,
      "longitude":100,
      "dataCadastro":"2016-05-13"
      "ultimaReceita": 502,
      "receitaArtDisponivel": 42,
      "artVinculada": "123"
   }
]

```
