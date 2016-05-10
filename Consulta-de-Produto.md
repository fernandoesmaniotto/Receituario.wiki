A consulta de produto oferece ao usuário 2 serviços para obter as informações, os quais são:

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/produto/consultar/todos?chave=123

- GET http://158.69.42.127/Integracao/receituario/api/v1/produto/consultar/nome?chave=123&nomeProduto=Locker

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `nomeProduto`: Nome do produto que deseja realizar a consulta.

### Retorno

- `idProduto` (Integer): Identificador único
- `nomeProduto` (String): Nome do produto
- `registroMapa` (String) Registro do mapa
- `ativo` (boolean) Se o produto esta ativo

### Exemplos
- GET http://158.69.42.127/Integracao/receituario/api/v1/produto/consultar/nome?chave=123&nomeProduto=Locker
```json
{
   "produto":[
      {
         "idProduto":1,
         "nomeProduto":"Locker",
         "registroMapa":"14211",
         "ativo":true
      }
   ]
}
```

