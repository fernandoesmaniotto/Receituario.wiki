A API do Receituário Agronômico oferece um serviço para cadastrar a Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

- `idProdutorRural` (Integer) (__obrigatório__): ID Produtor Rural da base de dados do Receituário.
- `idAgronomo` (Integer) (__obrigatório__): ID do agrônomo da base de dados do Receituário.
- `latitude` (Decimal) : Latitude da fazenda.
- `longitude` (Decimal) : Longitude da fazenda.
- `dataEmissao` (Date) : Data de emissão da receita - padrão: yyyy-MM-dd
- `tipoRegistro` (String) : 
- `dataCadastro` (Date) (__obrigatório__): Data do cadastro da receita - padrão: yyyy-MM-dd
- `dataAtualizacao` (Date) : - padrão: yyyy-MM-dd

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir

Content-Type: application/json

```json
{
   "produtorRural":{
      "idProdutorRural":2
   },
   "agronomo":{
      "idAgronomo":4
   },
   "latitude":200,
   "longitude":200,
   "dataEmissao":"",
   "tipoRegistro":"S",
   "dataCadastro":"2016-05-10",
   "dataAtualizacao":""
}
```