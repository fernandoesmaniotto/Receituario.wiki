A consulta de alvo oferece ao usuário 3 serviços para obter as informações, os quais são:

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/todos?chave=123

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/nome?chave=123&nomeAlvo=Acacia%20farnesiana

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `nomeAlvo`: Valor passado para retornar dados de um especifico alvo
- `idCultura`: Valor passado para retornar dados de um determinado alvo por cultura
- `idProduto`: Valor passado para retornar dados de um determinado alvo por produto

### Retorno

- `idAlvo` (Integer): Identificador único
- `nomeComum` (String): Nome comum da praga, ex: Abacate
- `nomeCientifico` (String) Nome cientifico da praga
- `codSiagro` (Integer) Código do Siagro

### Exemplos

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/todos?chave=123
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

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/nome?chave=123&nomeAlvo=Acacia%20farnesiana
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
- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1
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
