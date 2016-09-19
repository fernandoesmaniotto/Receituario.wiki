A API do Receituário oferece um serviço para emissão da Receita Agronômica.

<!--
## POST Emitir Receita
-->

### URLs

- POST http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/receita/emitir

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idReceita` (Integer) (__obrigatório__): ID da Receita que deseja emitir.
- `dataEmissao` (Date) (__obrigatório__): Data da emissão da receita - padrão: yyyy-MM-dd.

### Exemplo

- POST http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/receita/emitir

Content-Type: application/json

```json
{
   "idReceita": 4,
   "dataEmissao":"2016-05-16"
}
```

### Retorno

- `idReceita` (Integer): ID da Receita..
- `dataEmissao` (Date): Data de emissão da Receita.
- `nomeProdutor` (String) Nome do produtor.
- `cpfCnpjProdutor` (String) cpf/cnpj do produtor.
- `estado` (String) Estado/Sigla do produtor .
- `municipio` (String) Município do produtor.
- `localAplicacao` (String) Local de aplicação da propriedade.
- `unidRecebimento` (String) Unidade de recebimento.
- `endereco` (String) Endereço do produtor.
- `telefone` (String) Telefone do produtor.
- `nomeAgronomo` (String) Nome do agrônomo.
- `cpf` (String) CPF do agrônomo.
- `profissao` (String) Profissão do agrônomo.
- `crea` (String) Número do crea do agrônomo.
- `nomeEmpresa` (String) Nome da empresa.
- `cnpjEmpresa` (String) CNPJ da empresa.
- `cepEmpresa` (String) CEP da empresa.
- `estadoEmpresa` (String) Estado da empresa.
- `municipioEmpresa` (String) Município da empresa.
- `ultimaReceitaEmitida` (Integer) Número da última receita emitida.
- `artVinculada` (String) Valor da ART vincula a receita emitida.
- `receitaArtDisponivel` (Integer) Quantidade de receita disponível por ART.
- `itens` (List) Lista dos itens da receita.
   - `idReceitaItem` (Integer) ID do item da receita.
   - `nomeProduto` (String) Nome do produto.
   - `classeToxicologicaProduto` (String) Classe toxicológica.
   - `descPrimeiroSocorroProduto` (String) Descrição dos primeiros socorros.
   - `descIncompatibilidadeProduto` (String) Descrição de incompatibilidades.
   - `codSiagroProduto` (Integer) Código do siagro do produto.
   - `nomeComumCultura` (String) Nome comum da cultura.
   - `nomeCientificoCultura` (String) nome científico da cultura.
   - `codSiagroCultura` (Integer) Código siagro da cultura.
   - `nomeComumAlvo` (String) Nome comum do alvo.
   - `nomeCientificoAlvo` (String) Nome científico do alvo.
   - `codSiagroAlvo` (Integer) Código siagro do alvo.
   - `intervaloSeguranca` (Integer) Intervalo de segurança.
   - `volumeCalda` (Integer) ID do item da receita.
   - `descRecomendacoes` (String) Descrição das recomendações.
   - `descEquipamentoAplicacao` (String) Descrição do equipamento de aplicação.
   - `descPrecaucaoUso` (String) Descrição das precauções de uso.
   - `dose` (Long) Dose.
   - `qtdeAdquirir` (Integer) Quantidade a adquirir.
   - `idUnidadeAdquirir` (Integer) Unidade adquirir.
   - `descEpocaAplicPraga` (String) Descrição da época de aplicação da praga.
   - `areaAplicacao` (Long) Área de aplicação.
   - `diagnostico` (String) Descrição do diagnostico.
   - `descEpocaAplicCultura` (String) Descrição da época aplicação da cultura.
   - `nAplicacoes` (Integer) Número de aplicações.
   - `descModoAplicacao` (Integer) Descrição do modo de aplicação.
   - `descEpi` (Integer) Descrição do EPI.
   - `unidadeDose` (String) Unidade da dose.
   - `tipoAplicacao` (String) Tipo de aplicação.
   - `localAplicacao` (String) Local de aplicação.
   - `ingredienteAtivo` (List) Lista de descrição de ingredientes ativos.
   - `meioAmbiente` (List) Lista de descrição de meio ambiente.

```json
{
   "idReceita":4,   
   "dataEmissao":"2016-05-15",
   "nomeProdutor":"AGRICULTOR 4 TESTE",
   "cpfCnpjProdutor":"12344444444",
   "estado":"Acre-AC",
   "municipio":"Alta Floresta D\u0027Oeste",
   "localAplicacao":"FAZENDA QUATRO",
   "unidRecebimento":"UNIDADE DE RECEBIMENTO QUATRO BARRAS",
   "endereco":"BR",
   "telefone":"444444555454",
   "nomeAgronomo":"AGRONOMO MARCOS TESTE 4",   
   "cpf":"44444444444",
   "profissao":"ENGENHEIRO AGRÔNOMO 4",
   "crea":"444444/D",
   "nomeEmpresa":"Fernando",
   "cnpjEmpresa":"14.226.464/0001-25",
   "cepEmpresa":"83820-000",
   "estadoEmpresa":"Paraná-PR",
   "municipioEmpresa":"Mandirituba",
   "ultimaReceitaEmitida": 501,
   "artVinculada": "1",
   "receitaArtDisponivel": 43,
   "itens":[
      {
         "idReceitaItem":5,
         "nomeProduto":"Emerald",
         "classeToxicologicaProduto":"II - Altamente Tóxico",
         "descPrimeiroSocorroProduto":"Procure logo um serviço médico de emergência levando a embalagem, rótulo, bula e/ou receituário agronômico do produto.\r\nINGESTÃO: Se engolir o produto, não provoque vômito. Caso o vômito ocorra naturalmente, deite a pessoa de lado. Não dê nada para beber ou comer.\r\nOLHOS: Em caso de contato, lave com muita água corrente durante pelo menos 15 minutos. Evite que a água de lavagem entre no outro olho.\r\nPELE: Em caso de contato, tire a roupa contaminada e lave a pele com muita água corrente e sabão neutro.\r\nINALAÇÃO: Se o produto for inalado (“respirado”), leve a pessoa para um local aberto e ventilado.\r\nA pessoa que ajudar deveria proteger-se da contaminação usando luvas e avental impermeáveis, por exemplo.",
         "descIncompatibilidadeProduto":"",
         "codSiagroProduto":1461,
         "nomeComumCultura":"Algodão",
         "nomeCientificoCultura":"Gossypium hirsutum L.",
         "codSiagroCultura":46,
         "nomeComumAlvo":"Ramulária",
         "nomeCientificoAlvo":"Ramularia areola",
         "codSiagroAlvo":2086,
         "intervaloSeguranca":28,
         "volumeCalda":200,
         "descRecomendacoes":"Descrição das recomendações",
         "descEquipamentoAplicacao":"Descrição do equipamento de aplicação",
         "descPrecaucaoUso":"Não aplique o produto na presença de ventos fortes, nas horas mais quente do dia ou com baixa umidade relativa do ar.",
         "dose":300,
         "qtdeAdquirir":1,
         "idUnidadeAdquirir":1,
         "descEpocaAplicPraga":"Infecção",
         "areaAplicacao":100,
         "descEpocaAplicCultura":"Pós-emergente",
         "nAplicacoes":3,
         "descModoAplicacao":"Descrição do modo de aplicação",
         "descEpi":"Utilize equipamento de proteção individual - EPI: macacão de algodão hidrorrepelente com mangas compridas passando por cima do punho das luvas e as pernas das calças por cima das botas; botas de borracha; mascara com filtro combinado (filtro químico contra vapores orgânicos e filtro mecânico classe P2), óculos de segurança com proteção lateral, touca árabe e luvas de nitrila.",
         "unidadeDose":"Unidade da dose",
         "tipoAplicacao":"Pulverização",
         "localAplicacao":"Na cultura",
         "ingredienteAtivo":[
            "Tetraconazol - 12.5%"
         ],
         "meioAmbiente":[
            " - Produto PERIGOSO ao Meio Ambiente (CLASSE III).",
            " - Este produto é ALTAMENTE PERSISTENTE no meio ambiente."
         ]
      }
   ]
}
```
