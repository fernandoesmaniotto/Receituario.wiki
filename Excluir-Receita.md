A API do Receituário oferece uma forma para excluir o cabeçalho da receita.

<!--
## POST Excluir Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/excluir?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idReceita` (Integer) (__obrigatório__): ID da Receita a ser excluída.


### Exemplo envio

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/excluir?chave=123

Content-Type: application/json

```json
{   
   "idReceita":13
}
```

### Exemplo retorno
```json
{
  "sucesso": {
    "mensagem": "Item 13 Excluído com sucesso."
  }
}
```