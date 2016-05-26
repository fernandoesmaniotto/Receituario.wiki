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
- `areaAplicacao` (Integer) (__obrigatório__):área calculada em função da dose e nº aplic.
- `descEquipamentoAplicacao` (String): descrição do equip. aplic.
- `descRecomendacoes` (String): recomendações de uso do prod.
- `descModoAplicacao` (String) (__obrigatório__): modo de aplicação do prod.
- `obs` (String) (__obrigatório__): campo para observações.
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
   "dose":1100,
   "nAplicacoes":2,
   "idUnidadeAdquirir": 1,
   "qtdeAdquirir":1,
   "volumeCalda":200,
   "areaAplicacao":200,
   "intervaloSeguranca":1000, 
   "descEquipamentoAplicacao":"Equipamento de aplicação",
   "descRecomendacoes":"Recomendações",  
   "descModoAplicacao":"Modo de aplicação",  
   "obs":"teste",  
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