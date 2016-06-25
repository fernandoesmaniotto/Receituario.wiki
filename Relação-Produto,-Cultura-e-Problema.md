A APi do Receituário oferece uma forma para o usuário buscar informações para montar a receita agronômica relacionando o produto, cultura e problema.

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/carregar?chave=123&idProduto=1&idCultura=12&idAlvo=327&idProdutor=2


## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário.
- `idProduto`: ID do produto cadastrado na base do Receituário.
- `idCultura`: ID da cultura cadastrado na base do Receituário.
- `idAlvo`: ID do alvo cadastrado na base do Receituário.
- `idProdutor`: ID do Produtor Rural cadastrado na base do Receituário.

### Retorno

- `idProduto` (Integer): ID do produto da base do receituário.
- `nomeProduto` (String): Nome do produto.
- `codSiagroProduto` (Integer): Código do siagro do produto.
- `classeToxicologica` (String): Classe toxicológica do produto.
- `idCultura` (Integer) ID da cultura da base do receituário.
- `nomeComumCultura` (String) Nome comum da cultura.
- `nomeCientificoCultura` (String) Nome científico da cultura.
- `codSiagroCultura` (Integer) Código do siagro da cultura.
- `nomeCientificoPraga` (String) Nome científico da praga.
- `nomeComumPraga` (String) Nome comum da praga.
- `codSiagroAlvo` (Integer) Código do siagro da praga.
- `doseMin` (Integer): dose mínima de aplicação .
- `doseMax` (Integer): dose máxima de aplicação.
- `volumeCalda` (Integer): Volume da calda.
- `numeroAplicacoesMin` (Integer): número mínimo de aplicações do prod.
- `numeroAplicacoesMax` (Integer): número máximo de aplicações do prod. 
- `intervaloSeguranca` (Integer): número máximo de aplicações do prod. 
- `unidadeCultura` (String) Unidade da cultura..
- `unidadeAplicacao` (String) Unidade de aplicação.
- `descAntidotoTratamento` (String) Descrição do antídoto de tratamento.
- `descEpi` (String) Descrição do EPI.
- `descIncompatibilidade` (String) Descrição de incompatibilidades.
- `descPrecaucaoUso` (String) Descrição de precaução de uso.
- `descPrimeiroSocorro` (String) Descrição de primeiros socorros.
- `epocaCultura` (String) Época da cultura.
- `epocaPraga` (String) Época da praga.
- `descModoAplicacao` (String) Descrição do modo de aplicação.
- `tipoAplicacao` (String) Tipo de aplicação.
- `localAplicacao` (String) Local de aplicação aplicação.
- `idUnidadeDose` (Integer) ID da unidade da dose
- `ambientes` (Array String) Lista de meio ambientes.
- `ingredientes` (Array String) Lista de ingredientes ativos.

### Exemplos

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/carregar?chave=123&idProduto=1&idCultura=12&idAlvo=327&idProdutor=2
```json
[
   {
      "idProduto":1,
      "nome":"Locker",
      "codSiagroProduto":1763,
      "classeToxicologica":"III - Medianamente Tóxico",
      "idCultura":12,
      "nomeCientificoCultura":"Gossypium hirsutum L.",
      "nomeComumCultura":"Algodão",
      "codSiagroCultura":46,
      "idAlvo":327,
      "nomeCientificoPraga":"Colletotrichum gossypii var. cephalosporioides",
      "nomeComumPraga":"Ramulose",
      "codSiagroAlvo":2472,
      "doseMax":1250.0,
      "doseMin":1000.0,
      "volumeCalda":200,
      "numeroAplicacoesMax":3,
      "numeroAplicacoesMin":1,
      "intervaloSeguranca":30,
      "unidadeCultura":"mL/ha",
      "unidadeAplicacao":"L/ha",
      "descAntidotoTratamento":"Observar na bula do produto os procedimentos médicos quanto a antídotos e tratamentos.",
      "descEpi":"Utilize equipamento de proteção individual - EPI: macacão de algodão hidrorepelente com mangas compridas passando por cima do punho das luvas e as pernas das calças por cima das botas; botas de borracha; máscara com químico para vapores orgânicos e filtro mecânico classe P3; óculos de segurança; touca árabe e luvas de nitrila.",
      "descIncompatibilidade":"",
      "descPrecaucaoUso":"Aplicar com temperatura inferior a 27 ºC, com umidade relativa acima de 60% e ventos de no máximo 10 km/hora. É PROIBIDA a aplicação através de equipamentos manuais (costal).",
      "descPrimeiroSocorro":"Procure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.\r\nINGESTÃO: Não induzir o vômito. Em caso de vômito, manter a cabeça abaixo do nível dos quadris ou em posição lateral, se o indivíduo estiver deitado, para evitar aspiração do conteúdo gástrico. Procurar um serviço de saúde levando a embalagem, rótulo, bula ou receituário agronômico do produto. \r\nOLHOS: Retirar lentes de contato se presentes. Lavar os olhos com água corrente em abundância por 15 minutos elevando as pálpebras ocasionalmente. Procure o médico levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nPELE: Remover roupas e sapatos contaminados. Lavar as áreas atingidas com água corrente e sabão em abundância. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nINALAÇÃO: Remover a vítima para local arejado. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nProcure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.",
      "epocaCultura":"Pós-emergente",
      "epocaPraga":"Infecção",
      "descModoAplicacao":"Pulverizar no aparecimento dos primeiros sintomas da doença. Repetir a aplicação, se necessário, em intervalos de 10 a 15 dias. Usar óleo mineral na dose de 0,5 % v/v, até um máximo de 0,6 L/ha.",
      "tipoAplicacao":"Pulverização",
      "localAplicacao":"Na cultura",
      "idUnidadeDose":19,
      "ambientes":[
         " - Produto MUITO PERIGOSO ao Meio Ambiente (CLASSE II)."
      ],
      "ingredientes":[
         "Carbendazim - 20%",
         "Tebuconazol - 10%",
         "Cresoxim-metílico - 12.5%"
      ]
   }
]
```
