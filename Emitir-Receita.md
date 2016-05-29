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
  "idReceita": 4,
  "dataEmissao": "2016-05-15",
  "nomeProdutor": "Fernando",
  "cpfCnpjProdutor": "000000",
  "estado": "Paraná-PR",
  "municipio": "Abatiá",
  "localAplicacao": "teste",
  "unidRecebimento": "un",
  "endereco": "Teste",
  "telefone": "000000",
  "nomeAgronomo": "Fernado",
  "ultimaReceita": 1,
  "nReceita": 10,
  "cpf": "0000000000",
  "profissao": "Agronomo",
  "crea": "0000",
  "itens": [
    {
      "idReceitaItem": 4,
      "nomeProduto": "Locker",
      "classeToxicologicaProduto": "classe toxicologica",
      "descPrimeiroSocorroProduto": "Procure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.\r\nINGESTÃO: Não induzir o vômito. Em caso de vômito, manter a cabeça abaixo do nível dos quadris ou em posição lateral, se o indivíduo estiver deitado, para evitar aspiração do conteúdo gástrico. Procurar um serviço de saúde levando a embalagem, rótulo, bula ou receituário agronômico do produto. \r\nOLHOS: Retirar lentes de contato se presentes. Lavar os olhos com água corrente em abundância por 15 minutos elevando as pálpebras ocasionalmente. Procure o médico levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nPELE: Remover roupas e sapatos contaminados. Lavar as áreas atingidas com água corrente e sabão em abundância. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nINALAÇÃO: Remover a vítima para local arejado. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nProcure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.",
      "descIncompatibilidadeProduto": "incompatibilidade do produto",
      "codSiagroProduto": 1,
      "nomeComumCultura": "Algodão",
      "nomeCientificoCultura": "Gossypium hirsutum L.",
      "codSiagroCultura": 46,
      "nomeComumAlvo": "Mancha-de-Alternaria",
      "nomeCientificoAlvo": "Alternaria alternata",
      "codSiagroAlvo": 986,
      "intervaloSeguranca": 1,
      "volumeCalda": 1,
      "descRecomendacoes": "recomentações",
      "descEquipamentoAplicacao": "equipamento de aplicação",
      "descPrecaucaoUso": "precaução de uso",
      "dose": 1,
      "qtdeAdquirir": 1,
      "idUnidadeAdquirir": 1,
      "descEpocaAplicPraga": "descrição da época da aplicação da praga",
      "areaAplicacao": 1,
      "diagnostico": "diagnostico",
      "descEpocaAplicCultura": "descrição da aplicação cultura",
      "nAplicacoes": 1,
      "descModoAplicacao": "modo",
      "descEpi": "epi",
      "unidadeDose": "",
      "ingredienteAtivo": [
        "Carbendazim",
        "Tebuconazol",
        "Cresoxim-metílico"
      ],
      "meioAmbiente": [
        " - Produto MUITO PERIGOSO ao Meio Ambiente (CLASSE II)."
      ]
    },
    {
      "idReceitaItem": 5,
      "nomeProduto": "Locker",
      "classeToxicologicaProduto": "descrição classe toxicologica",
      "descPrimeiroSocorroProduto": "Procure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.\r\nINGESTÃO: Não induzir o vômito. Em caso de vômito, manter a cabeça abaixo do nível dos quadris ou em posição lateral, se o indivíduo estiver deitado, para evitar aspiração do conteúdo gástrico. Procurar um serviço de saúde levando a embalagem, rótulo, bula ou receituário agronômico do produto. \r\nOLHOS: Retirar lentes de contato se presentes. Lavar os olhos com água corrente em abundância por 15 minutos elevando as pálpebras ocasionalmente. Procure o médico levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nPELE: Remover roupas e sapatos contaminados. Lavar as áreas atingidas com água corrente e sabão em abundância. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nINALAÇÃO: Remover a vítima para local arejado. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nProcure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.",
      "descIncompatibilidadeProduto": "descrição da incompatibilidade",
      "codSiagroProduto": 1,
      "nomeComumCultura": "Algodão",
      "nomeCientificoCultura": "Gossypium hirsutum L.",
      "codSiagroCultura": 46,
      "nomeComumAlvo": "Ramulose",
      "nomeCientificoAlvo": "Colletotrichum gossypii var. cephalosporioides",
      "codSiagroAlvo": 2472,
      "intervaloSeguranca": 1000,
      "volumeCalda": 200,
      "descRecomendacoes": "descrição das recomendações",
      "descEquipamentoAplicacao": "descrição do equipamento de aplicação",
      "descPrecaucaoUso": "descrição da precaução de uso",
      "dose": 1100,
      "qtdeAdquirir": 1,
      "idUnidadeAdquirir": 1,
      "descEpocaAplicPraga": "descrição da época da praga",
      "areaAplicacao": 200,
      "diagnostico": "diagnostico",
      "descEpocaAplicCultura": "descrição aplicação cultura,
      "nAplicacoes": 2,
      "descModoAplicacao": "modo",
      "descEpi": "descrição EPI",
      "unidadeDose": "unidade da dose",
      "ingredienteAtivo": [
        "Carbendazim",
        "Tebuconazol",
        "Cresoxim-metílico"
      ],
      "meioAmbiente": [
        " - Produto MUITO PERIGOSO ao Meio Ambiente (CLASSE II)."
      ]
    }
  ]
}
```