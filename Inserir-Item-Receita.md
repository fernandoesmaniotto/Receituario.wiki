A API do Receituário Agronômico oferece um serviço para inserir item na Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Item Receita
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/receita/inserir/item?chave=123

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProduto` (Integer) (__obrigatório__): ID do município.
- `idReceita` (Integer) (__obrigatório__): ID do município.
- `idUnidadeAdquirir` (Integer) (__obrigatório__): ID do município.
- `dose` (Integer) (__obrigatório__): ID do município.
- `nAplicacoes` (Integer) (__obrigatório__): ID do município.
- `qtdeAdquirir` (Integer) (__obrigatório__): ID do município.
- `volumeCalda` (Integer) (__obrigatório__): ID do município.
- `areaAplicacao` (Integer) (__obrigatório__): ID do município.
- `intervaloSeguranca` (Integer) (__obrigatório__): ID do município.
- `descClassToxicologica` (Integer) (__obrigatório__): ID do município.
- `descIngredienteAtivo` (Integer) (__obrigatório__): ID do município.
- `descEpocaAplicCultura` (Integer) (__obrigatório__): ID do município.
- `descEpocaAplicPraga` (Integer) (__obrigatório__): ID do município.
- `descPrecaucaoUso` (Integer) (__obrigatório__): ID do município.
- `descEquipamentoAplicacao` (Integer) (__obrigatório__): ID do município.
- `descRecomendacoes` (Integer) (__obrigatório__): ID do município.
- `descIncompatibilidades` (Integer) (__obrigatório__): ID do município.
- `obs` (Integer) (__obrigatório__): ID do município.
- `diagnostico` (Integer) (__obrigatório__): ID do município.
- `dataCadastro` (Integer) (__obrigatório__): ID do município.
- `dataAtualizacao` (Integer) (__obrigatório__): ID do município.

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