A API do Receituário oferece uma forma para excluir o cabeçalho da receita.

<!--
## POST Excluir Receita
-->

### URLs

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/excluir?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idReceita` (Integer) (__obrigatório__): ID da Receita a ser excluída.


### Exemplo

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/excluir?chave=123

Content-Type: application/json

```json
{   
   "idReceita":13
}
```

### Retorno

- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "mensagem": "Item 13 Excluído com sucesso."
  }
}
```