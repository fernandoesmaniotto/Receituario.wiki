A API do Receituário oferece um serviço para consultar a Receita pendente.

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/consultar/receita/pendente?idReceita=4

## Parâmetros

- `idReceita`: ID da Receita que deseja consulta.

### Retorno

- `idReceita` (Integer): ID da Receita
- `numeroReceita`: (Integer): Número da Receita emitida.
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
- `ultimaReceita` (Integer): Número da última Receita emitida
- `receitaArtDisponivel` (Integer): Quantidade de Receita por ART disponível
- `artVinculada` (String): ART vincula a emissão da Receita

```json
[
   {
      "idReceita":4,
      "numeroReceita": 501,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":4,
      "nomeAgronomo":"Fernando usuário teste",
      "latitude":200,
      "longitude":200,
      "dataEmissao":"2016-05-15",
      "tipoRegistro":"S",
      "dataCadastro":"2016-05-09"
      "ultimaReceita": 501,
      "receitaArtDisponivel": 43,
      "artVinculada": "123"
   }
]

```
