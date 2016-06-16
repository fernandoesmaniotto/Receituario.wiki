A API do Receituário oferece um serviço para consultar a Receita pendente.

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/consultar/receita/pendente?chave=123&idReceita=4

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `idReceita`: ID da Receita que deseja consulta.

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

```json
[
   {
      "idReceita":4,
      "idProdutorRural":2,
      "nomeProdutorRural":"Fernando teste produtor",
      "idAgronomo":4,
      "nomeAgronomo":"Fernando usuário teste",
      "latitude":200,
      "longitude":200,
      "dataEmissao":"2016-05-15",
      "tipoRegistro":"S",
      "dataCadastro":"2016-05-09"
   }
]

```
