A API do Receituário Agronômico oferece um serviço para inserir item na Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Item Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir/item?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProduto` (Integer): ID do município.
- `idProduto (Integer): ID do produto.
- `idReceita (Integer): ID da receita.
- `idUnidadeAdquirir (Integer): ID forma de comercialização produto.
- `dose (Integer): Dose do produto.
- `nAplicacoes (Integer): número de aplicações do produto.
- `qtdeAdquirir (Integer): quantidade a adquirir (essa informação já vem do Faturamento/venda do produto).
- `volumeCalda (Integer): volume de calda em L/ha do produto.
- `areaAplicacao (Integer):área calculada em função da dose e nº aplic.
- `intervaloSeguranca (Integer): Intervalo entre uma aplicação e outra.
- `descClassToxicologica (String): classe toxicológica do produto.
- `descIngredienteAtivo (String): Ingrediente ativo do produto.
- `descEpocaAplicCultura (String): época de aplicação em função da cultura.
- `descEpocaAplicPraga (String): época de aplicação em função da praga.
- `descPrecaucaoUso (String): precauções de uso do produto.
- `descEquipamentoAplicacao (String): descrição do equip. aplic.
- `descRecomendacoes (String): recomendações de uso do prod.
- `descIncompatibilidades (String): incompatibilidade entre prod.
- `obs` (String): campo para observações.
- `diagnostico` (Integer) (obrigatório): diagnóstico.
- `dataCadastro` (Date): data do cadastro.
- `dataAtualizacao` (Date): data de atualização do cadastro.


### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir
Content-Type: application/json

```json
{
   "produto":{
      "idProduto":1
   },
   "cultura":{
      "idCultura":12
   },
   "praga":{
      "idPragas":327
   },
   "receita":{
      "idReceita":4
   },
   "idUnidadeAdquirir":1,
   "dose":1100,
   "nAplicacoes":2,
   "qtdeAdquirir":1,
   "volumeCalda":200,
   "areaAplicacao":200,
   "intervaloSeguranca":1000,
   "descClassToxicologica":"T",
   "descIngredienteAtivo":"T",
   "descEpocaAplicCultura":"T",
   "descEpocaAplicPraga":"T",
   "descPrecaucaoUso":"T",
   "descEquipamentoAplicacao":"T",
   "descRecomendacoes":"T",
   "descIncompatibilidades":"T",
   "obs":"teste",
   "diagnostico":"T",
   "dataCadastro":"2016-05-10",
   "dataAtualizacao":""
}
```

### Retorno

- `idItemReceita` (Integer): ID do Item da Receita.
- `dataCadastro` (Date): Data do cadastro.
- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "idItemReceita": 8,
    "dataCadastro": "2016-05-09",
    "mensagem": "Item inserido com sucesso!"
  }
}
```