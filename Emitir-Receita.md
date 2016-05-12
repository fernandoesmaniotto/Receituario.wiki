A API do Receituário oferece um serviço para emissão da Receita Agronômica.

<!--
## POST Emitir Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/emitir?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idReceita` (Integer) (__obrigatório__): ID da Receita que deseja emitir.
- `dataEmissao` (Date) (__obrigatório__): Data da emissão da receita - padrão: yyyy-MM-dd.

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/emitir?chave=123

Content-Type: application/json

```json
{
   "idReceita": 4,
   "dataEmissao":"2016-05-16"
}
```

### Retorno

- `idReceita` (Integer): Identificador único
- `dataEmissao` (String): Nome comum da cultura, ex: Abacate
- `nomeProdutor` (String) Nome cientifico da cultura
- `enderecoPropriedade` (Integer) Código do Siagro
```json

{
  "receitaEmitida": [
    {
      "receita": {
        "idReceita": 4,
        "dataEmissao": "2016-05-15",
        "nomeProdutor": "Fernando",
        "enderecoPropriedade": "Teste",
        "nomeAgronomo": "Fernado vfvfv"
      },
      "itemReceita": [
        {
          "nomeProduto": "Locker",
          "nomeCientificoCultura": "Gossypium hirsutum L.",
          "nomeComumCultura": "Algodão",
          "nomeCientificoAlvo": "Alternaria alternata",
          "nomeComumAlvo": "Mancha-de-Alternaria",
          "areaAplicacao": 1,
          "dose": 1,
          "diagnostico": "T",
          "descEpocaAplicacaoCultura": "T",
          "numeroAplicacoes": 1
        }
      ]
    }
  ]
}
```