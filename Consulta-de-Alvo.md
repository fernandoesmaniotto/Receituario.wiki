A consulta de alvo oferece ao usuário 3 serviços para obter as informações, os quais são:

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/todos?chave=123

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/nome?chave=123&nomeAlvo=Acacia%20farnesiana

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1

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

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/nome?chave=123&nomeAlvo=Acacia%20farnesiana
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

