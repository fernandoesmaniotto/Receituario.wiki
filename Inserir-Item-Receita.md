A API do Receituário Agronômico oferece um serviço para inserir item na Receita Agronômica na base de dados do Receituário.

<!--
## POST Inserir Item Receita
-->

### URLs

- POST http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/receita/inserir/item

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idProduto` (Integer) (__obrigatório__): ID do produto.
- `idCultura` (Integer) (__obrigatório__): ID da cultura.
- `idPragas` (Integer) (__obrigatório__): ID da praga.
- `idReceita` (Integer) (__obrigatório__): ID da receita.
- `idLocalAplicacao` (Integer) (__obrigatório__): ID do local de aplicação.
- `dose` (Integer) (__obrigatório__): Dose do produto.
- `nAplicacoes` (Integer) (__obrigatório__): número de aplicações do produto.
- `qtdeAdquirir` (Integer) (__obrigatório__): quantidade a adquirir (essa informação já vem do Faturamento/venda do produto).
- `volumeCalda` (Integer) (__obrigatório__): volume de calda em L/ha do produto.
- `areaAplicacao` (Long) (__obrigatório__): área calculada em função da dose e nº aplic.
- `descEquipamentoAplicacao` (String) (__obrigatório__): Descrição do equipamento de aplicação.
- `descRecomendacoes` (String): Descrição das recomendações de uso do prod.
- `descModoAplicacao` (String) (__obrigatório__): Descrição do modo de aplicação do prod.
- `obs` (String): campo para observações.
- `dataCadastro` (Date): data do cadastro.
- `dataAtualizacao` (Date): data de atualização do cadastro.

### Exemplo

- POST http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/receita/inserir

Content-Type: application/json

```json
{
   "cultura":{
      "idCultura":12
   },
   "praga":{
      "idPragas":64
   },
   "produto":{
      "idProduto":1
   },
   "receita":{
      "idReceita":23
   },
   "localAplicacao": {
      "idLocalAplicacao": 3
   },
   "dose":1000,
   "nAplicacoes":1,
   "qtdeAdquirir":1,
   "volumeCalda":20,
   "areaAplicacao":100,
   "descEquipamentoAplicacao":"Descrição do equipamento de aplicação",
   "descRecomendacoes":"Descrição das recomendações",
   "descModoAplicacao":"Descrição do modo de aplicação",
   "obs":"Obs teste",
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