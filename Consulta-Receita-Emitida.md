A API do Receituário oferece um serviço para consultar a Receita emitida.

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/consultar/receita/emitida?chave=123&idReceita=4

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `idReceita`: ID da Receita que deseja consulta.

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
