A API do Receituário Agronômico oferece um serviço para cadastrar a Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

- `idProduto` (Integer) (__obrigatório__): ID do produto cadastrado na base de dados do Receituário.
- `idCultura` (Integer) (__obrigatório__): ID da cultura cadastrada na base de dados do Receituário.
- `idPragas` (Integer) (__obrigatório__): ID do alvo cadastrada na base do Receituário.
- `idReceita` (Integer) (__obrigatório__): ID da receita cadastrada na base do Receituário.

- `idUnidadeAdquirir` (Integr) : 
- `dose` (Integer) : 
- `nAplicacoes` (Integer) : 
- `qtdeAdquirir` (Integer):
- `volumeCalda` (Integer) : 
- `areaAplicacao` (Integer) : 
- `intervaloSeguranca` (Integer) : 
- `descClassToxicologica` (String) : 
- `descIngredienteAtivo` (String) : 
- `descEpocaAplicCultura` (String) : 
- `descEpocaAplicPraga` (String) : 
- `descPrecaucaoUso` (String) : 
- `descEquipamentoAplicacao` (String) : 
- `descRecomendacoes` (String) : 
- `descIncompatibilidades` (String) : 
- `obs` (String) : 
- `diagnostico` (String) :
- `dataCadastro` (Date) : - Data do cadastro do item - padrão: yyyy-MM-dd
- `dataAtualizacao` (Date) : - Data de atualização - padrão: yyyy-MM-dd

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