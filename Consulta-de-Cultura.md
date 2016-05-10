A consulta de cultura oferece ao usuário 3 serviços para obter as informações, os quais são:

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/todos?chave=123

- GET http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/nome?chave=123&nomeCultura=Abacate

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1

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

- GET http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/todos?chave=123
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
- GET http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/nome?chave=123&nomeCultura=Abacate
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
- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1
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
