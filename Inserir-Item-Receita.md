A API do Receituário Agronômico oferece um serviço para inserir item na Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Item Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir/item?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProduto` (Integer) (__obrigatório__): ID do produto.
- `idCultura` (Integer) (__obrigatório__): ID da cultura.
- `idPragas` (Integer) (__obrigatório__): ID da praga.
- `idReceita` (Integer) (__obrigatório__): ID da receita.
- `idUnidadeAdquirir` (Integer) (__obrigatório__): ID forma de comercialização produto.
- `dose` (Integer) (__obrigatório__): Dose do produto.
- `nAplicacoes` (Integer) (__obrigatório__): número de aplicações do produto.
- `qtdeAdquirir` (Integer) (__obrigatório__): quantidade a adquirir (essa informação já vem do Faturamento/venda do produto).
- `volumeCalda` (Integer) (__obrigatório__): volume de calda em L/ha do produto.
- `areaAplicacao` (Long) (__obrigatório__): área calculada em função da dose e nº aplic.
- `intervaloSeguranca` (Integer) (__obrigatório__): Intervalo de segurança.
- `descClassToxicologica` (String) (__obrigatório__): Descrição da classe toxicológica.
- `descIngredienteAtivo` (String) (__obrigatório__): Descrição do ingrediente ativo.
- `descEpocaAplicCultura` (String) (__obrigatório__): Descrição da época de aplicação Cultura.
- `descEpocaAplicPraga` (String) (__obrigatório__): Descrição da época de aplicação da praga.
- `descPrecaucaoUso` (String) (__obrigatório__): Descrição da precaução de uso.
- `descEquipamentoAplicacao` (String) (__obrigatório__): Descrição do equipamento de aplicação.
- `descIncompatibilidades` (String) (__obrigatório__): Descrição das incompatibilidades.
- `descEquipamentoAplicacao` (String): Descrição do equip. aplic.
- `descRecomendacoes` (String): Descrição das recomendações de uso do prod.
- `descModoAplicacao` (String) (__obrigatório__): Descrição do modo de aplicação do prod.
- `descEpi` (String) (__obrigatório__): Descrição do EPI.
- `unidadeDose` (String) (__obrigatório__): Unidade da dose.
- `obs` (String): campo para observações.
- `diagnostico` (String) (__obrigatório__): Diagnostico.
- `dataCadastro` (Date): data do cadastro.
- `dataAtualizacao` (Date): data de atualização do cadastro.

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir
Content-Type: application/json

```json
{
   "cultura":{
      "idCultura":12
   },
   "pragas":{
      "idPragas":64
   },
   "produto":{
      "idProduto":1
   },
   "receita":{
      "idReceita":4
   },
   "idUnidadeAdquirir":1,
   "dose":10,
   "nAplicacoes":1,
   "qtdeAdquirir":1,
   "volumeCalda":20,
   "areaAplicacao":100,
   "intervaloSeguranca":1,
   "descClassToxicologica":"Descrição classe toxicológica",
   "descIngredienteAtivo":"Descrição ingrediente ativo",
   "descEpocaAplicCultura":"Descrição da época aplicação cultura",
   "descEpocaAplicPraga":"Descrição da época de aplicação praga",
   "descPrecaucaoUso":"Descrição da precaução de uso",
   "descEquipamentoAplicacao":"Descrição do equipamento de aplicação",
   "descRecomendacoes":"Descrição das recomendações",
   "descIncompatibilidades":"Descrição das incompatibilidades",
   "descModoAplicacao":"Descrição do modo de aplicação",
   "descEpi":"Descrição do EPI",
   "unidadeDose":"Unidade da dose",
   "obs":"Obs teste",
   "diagnostico":"Diagnostico",
   "dataCadastro":"2016-29-05",
   "dataAtualizacao":"2016-29-05"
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