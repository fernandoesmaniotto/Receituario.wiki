A consulta de cultura oferece ao usuário 3 serviços para obter as informações, os quais são:

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/todos?chave=123

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/nome?chave=123&nomeCultura=Abacate

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/produto?chave=123&idProduto=1

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `nomeCultura`: Valor passado para retornar dados de uma cultura
- `idProduto`: Valor passado para retornar dados de um determinada cultura por produto

### Retorno

- `idCultura` (Integer): Identificador único
- `nomeComum` (String): Nome comum da cultura, ex: Abacate
- `nomeCientifico` (String) Nome cientifico da cultura
- `codSiagro` (Integer) Código do Siagro

### Exemplos

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/todos?chave=123
```json
{
   "cultura":[
      {
         "idCultura":1,
         "nomeComum":"Abacate",
         "nomeCientifico":"Persea americana Mill.",
         "codSiagro":17
      },
      {
         "idCultura":2,
         "nomeComum":"Abacaxi",
         "nomeCientifico":"Ananas comosus",
         "codSiagro":18
      },
      {
         "idCultura":3,
         "nomeComum":"Abóbora",
         "nomeCientifico":"Cucurbita spp.",
         "codSiagro":19
      },
      {
         "idCultura":4,
         "nomeComum":"Abobrinha",
         "nomeCientifico":"Cucurbita pepo",
         "codSiagro":22
      },
      {
         "idCultura":5,
         "nomeComum":"Acelga",
         "nomeCientifico":"Beta vulgaris L.",
         "codSiagro":0
      },
      {
         "idCultura":6,
         "nomeComum":"Acerola",
         "nomeCientifico":"Malpighia glabra L.",
         "codSiagro":0
      }
   ]
}
```
- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/nome?chave=123&nomeCultura=Abacate
```json
{
   "cultura":[
      {
         "idCultura":1,
         "nomeComum":"Abacate",
         "nomeCientifico":"Persea americana Mill.",
         "codSiagro":17
      }
   ]
}
```
- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/cultura/consultar/produto?chave=123&idProduto=1
```json
{
   "cultura":[
      {
         "idCultura":12,
         "nomeComum":"Algodão"
      },
      {
         "idCultura":71,
         "nomeComum":"Feijão"
      },
      {
         "idCultura":132,
         "nomeComum":"Soja"
      },
      {
         "idCultura":137,
         "nomeComum":"Trigo"
      }
   ]
}
```
