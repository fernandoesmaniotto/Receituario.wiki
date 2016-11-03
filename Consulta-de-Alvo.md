A consulta de alvo oferece ao usuário 3 serviços para obter as informações:

### URLs

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/todos

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/nome?nomeAlvo=Acacia%20farnesiana

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/cultura/produto?idCultura=12&idProduto=1

## Parâmetros

- `nomeAlvo`: Nome do alvo que se deseja realizar a pesquisa.
- `idCultura`: ID da cultura que se deseja realizar a pesquisa.
- `idProduto`: ID do produto que se deseja realizar a pesquisa.

### Retorno

- `idAlvo` (Integer): ID do alvo.
- `nomeComum` (String): Nome comum da praga, ex: Abacate.
- `nomeCientifico` (String) Nome científico da praga.
- `codSiagro` (Integer) Código do Siagro.

### Exemplos

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/todos
```json
{
   "alvo":[
      {
         "idAlvo":1,
         "nomeComum":"Aromita",
         "nomeCientifico":"Acacia farnesiana",
         "codSiagro":1689
      },
      {
         "idAlvo":2,
         "nomeComum":"Serra-goela",
         "nomeCientifico":"Acacia paniculata",
         "codSiagro":1124
      },
      {
         "idAlvo":3,
         "nomeComum":"Arranha-gato ",
         "nomeCientifico":"Acacia plumosa",
         "codSiagro":1389
      },
      {
         "idAlvo":4,
         "nomeComum":"Besouro-das-mudas",
         "nomeCientifico":"Acalymma sp.",
         "codSiagro":0
      },
      {
         "idAlvo":5,
         "nomeComum":"Gorgulho-do-feijão, caruncho",
         "nomeCientifico":"Acanthoscelides obtectus",
         "codSiagro":972
      }
   ]
}
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/nome?nomeAlvo=Acacia%20farnesiana
```json
{
   "alvo": [
      {
         "idAlvo": 1,
         "nomeComum": "Aromita",
         "nomeCientifico": "Acacia farnesiana",
         "codSiagro": 1689
      }
   ]
}
```
- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/alvo/consultar/cultura/produto?idCultura=12&idProduto=1
```json
{
   "alvo":[
      {
         "idAlvo":64,
         "nomeCientifico":"Alternaria alternata"
      },
      {
         "idAlvo":327,
         "nomeCientifico":"Colletotrichum gossypii var. cephalosporioides"
      },
      {
         "idAlvo":1058,
         "nomeCientifico":"Ramularia areola"
      }
   ]
}
```
