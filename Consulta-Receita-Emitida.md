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
    }
  ]
}
```
