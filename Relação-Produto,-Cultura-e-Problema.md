A APi do Receituário oferece uma forma para o usuário buscar informações para montar a receita agronômica relacionando o produto, cultura e problema.

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/carregar?chave=123&idProduto=1&idCultura=12&idAlvo=327


## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário.
- `idProduto`: ID do produto cadastrado na base do Receituário.
- `idCultura`: ID da cultura cadastrado na base do Receituário.
- `idAlvo`: ID do alvo cadastrado na base do Receituário.

### Retorno

- `idProduto` (Integer): ID do produto da base do receituário.
- `nomeProduto` (String): Nome do produto.
- `idCultura` (Integer) ID da cultura da base do receituário.
- `nomeComumCultura` (String) Nome comum da cultura
- `nomeCientificoCultura` (String) Nome científico da cultura
- `epocaCultura` (String) Época de aplicação da cultura
- `idAlvo` (Integer) ID do alvo
- `doseMin` (Integer): dose mínima de aplicação .
- `doseMax` (Integer): dose máxima de aplicação.
- `numeroAplicacoesMin` (Integer): número mínimo de aplicações do prod.
- `numeroAplicacoesMax` (Integer): número máximo de aplicações do prod. 
- `unidadeAplicacao` (String): unidade de aplicação. Ex.: ml/ha, ml/100L, L/ha.
- `unidadeCultura` (String): quando a aplicação do produto é por unidade.
- `volumeCalda` (Integer): volume da mistura produto mais água a ser aplicado.
- `areaAplicacao` (Integer): área calculada em função da dose de aplicação.
- `dose` (Integer): dose do produto variável em função do alvo.
- `diagnostico` (String): relação entre cultura e problema.
- `descEpocaAplicacaoCultura` (String) Descrição da época de aplicação.
- `numeroAplicacoes` (Integer) Número de aplicações.
- `descAntidotoTratamento` (String): descrição do antídoto e tratamento.
- `descEpi` (String): descrição do Equipamento de Proteção Individual.
- `descIncompatibilidade` (String): Descrição da incompatibilidade dos produtos.
- `descModoAplicacao` (String): descrição do modo de aplicação do produto.
- `descPrecaucaoUso` (String): precauções de uso do produto.
- `descPrimeiroSocorro` (String): descrição dos primeiros socorros.


### Exemplos

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/carregar?chave=123&idProduto=1&idCultura=12&idAlvo=327
```json
[
    {
      "idProduto": 1,
      "nomeProduto": "Locker",
      "idCultura": 12,
      "nomeComumCultura": "Algodão",
      "nomeCientificoCultura": "Gossypium hirsutum L.",
      "epocaCultura": "Pós-emergente",
      "idAlvo": 327,
      "nomeComumPraga": "Ramulose",
      "nomeCientificoPraga": "Colletotrichum gossypii var. cephalosporioides",
      "epocaPraga": "Infecção",
      "doseMin": 1000,
      "doseMax": 1250,
      "numeroAplicacoesMin": 1,
      "numeroAplicacoesMax": 3,
      "unidadeAplicacao": "L/ha",
      "unidadeCultura": "mL/ha",
      "volumeCalda": 200,
      "descAntidotoTratamento": "Observar na bula do produto os procedimentos médicos quanto a antídotos e tratamentos.",
      "descEpi": "Utilize equipamento de proteção individual - EPI: macacão de algodão hidrorepelente com mangas compridas passando por cima do punho das luvas e as pernas das calças por cima das botas; botas de borracha; máscara com químico para vapores orgânicos e filtro mecânico classe P3; óculos de segurança; touca árabe e luvas de nitrila.",
      "descIncompatibilidade": "",
      "descModoAplicacao": "Pulverizar no aparecimento dos primeiros sintomas da doença. Repetir a aplicação, se necessário, em intervalos de 10 a 15 dias. Usar óleo mineral na dose de 0,5 % v/v, até um máximo de 0,6 L/ha.",
      "descPrecaucaoUso": "Aplicar com temperatura inferior a 27 ºC, com umidade relativa acima de 60% e ventos de no máximo 10 km/hora. É PROIBIDA a aplicação através de equipamentos manuais (costal).",
      "descPrimeiroSocorro": "Procure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.\r\nINGESTÃO: Não induzir o vômito. Em caso de vômito, manter a cabeça abaixo do nível dos quadris ou em posição lateral, se o indivíduo estiver deitado, para evitar aspiração do conteúdo gástrico. Procurar um serviço de saúde levando a embalagem, rótulo, bula ou receituário agronômico do produto. \r\nOLHOS: Retirar lentes de contato se presentes. Lavar os olhos com água corrente em abundância por 15 minutos elevando as pálpebras ocasionalmente. Procure o médico levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nPELE: Remover roupas e sapatos contaminados. Lavar as áreas atingidas com água corrente e sabão em abundância. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nINALAÇÃO: Remover a vítima para local arejado. Procure o médico, levando a embalagem, rótulo, bula ou receituário agronômico do produto.\r\nProcure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto."
    }
  ]
```