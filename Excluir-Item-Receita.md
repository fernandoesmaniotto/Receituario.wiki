A API do Receituário oferece uma forma para excluir itens adicionados na receita.

<!--
## POST Excluir item da receita
-->

### URLs

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/excluir/item?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idItensReceita` (Integer) (__obrigatório__): ID do item da receita a ser excluido.


### Exemplo

- POST http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/excluir/item?chave=123

Content-Type: application/json

```json
{   
   "idItensReceita":6
}
```

### Retorno

- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "mensagem": "Item 6 Excluído com sucesso."
  }
}
```