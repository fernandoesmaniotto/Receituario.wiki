A API do Receituário oferece um serviço para consultar a Receita emitida.

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/consultar/receita/emitida?chave=123&idReceita=4

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `idReceita`: ID da Receita que deseja consulta.

### Retorno

- `idReceita` (Integer): ID da Receita.
- `dataEmissao` (Date): Data de emissão da Receita.
- `nomeProdutor` (String) Nome do produtor.
- `enderecoPropriedade` (String) Endereço da propriedade.
- `nomeAgronomo` (String) Nome do agrônomo.
- `nomeProduto` (String) Nome do produto.
- `nomeCientificoCultura` (String) Nome científico da cultura. 
- `nomeCientificoAlvo` (String) Nome Cientifico do alvo. 
- `nomeComumAlvo` (String) Nome comum do alvo.
- `areaAplicacao` (Integer): área calculada em função da dose de aplicação.
- `dose` (Integer): dose do produto variável em função do alvo.
- `diagnostico` (String): relação entre cultura e problema.
- `descEpocaAplicacaoCultura` (String) Descrição da época de aplicação.
- `numeroAplicacoes` (Integer) Número de aplicações.
```json

{
  "receitaEmitida": [
    {
      "receita": {
        "idReceita": 4,
        "dataEmissao": "2016-05-15",
        "nomeProdutor": "Fernando",
        "enderecoPropriedade": "Propriedade rural teste.",
        "nomeAgronomo": "Fernado"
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
          "diagnostico": "",
          "descEpocaAplicacaoCultura": "",
          "numeroAplicacoes": 1
        }
      ]
    }
  ]
}
```
