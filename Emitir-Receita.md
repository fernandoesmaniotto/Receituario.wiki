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

- `idReceita` (Integer): ID da Receita.
- `dataEmissao` (Date): Data de emissão da Receita.
- `nomeProdutor` (String) Nome do produtor.
- `enderecoPropriedade` (String) Endereço da propriedade.
- `nomeAgronomo` (String) Nome do agrônomo.
- `nomeProduto` (String) Nome do produto.
- `nomeCientificoCultura` (String) Nome científico da cultura.
- `nomeComumCultura` (String) Nome comum da cultura. 
- `nomeCientificoAlvo` (String) Nome Cientifico do alvo. 
- `nomeComumAlvo` (String) Nome comum do alvo.
- `areaAplicacao` (Integer) tamanho da área onde será aplicado o produto
- `dose` (Integer) dose do produto comercial
- `diagnostico` (String) relação produto/cultura/problema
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