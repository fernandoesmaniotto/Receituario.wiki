A API do Receituário Agronômico oferece um serviço para cadastro de agrônomo na base de dados do Receituário.

<!--
## POST Agrônomo
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/agronomo/inserir

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idMunicipio` (Integer) (__obrigatório__): ID do município.
- `idEstado` (Integer) (__obrigatório__): ID do estado.
- `idEmpresaSistema` (Integer) (__obrigatório__): ID da empresa cadastrada.
- `nome` (String) (__obrigatório__): Nome do agronomo.
- `cpf` (String) (__obrigatório__): CPF do agronomo.
- `crea` (String) (__obrigatório__): Número do CREA do agronomo.
- `profissao` (String): Profissão do agronomo.
- `cep` (String): CEP do endereço do agronomo.
- `logradouro` (String) : Descrição do endereço do agronomo.
- `numero` (String) : Número do endereço.
- `complemento` (String): Complemento do endereço.
- `nReceitasArt` (Integer): Quantidade de receitas por ART.
- `nReceitasMes` (Integer): Quantidade de receitas por mês.
- `ultimaReceita` (Integer): ID da ultima receita emitida.
- `ativo` (boolean): Determina se o cadastro esta ativo ou não.
- `buscaArt` (String): campo desabilitado
- `artPrimaria` (String): Número de ART utilizada na emissão das Receitas Agro.
- `artSecundaria` (String): Número de ART que substitui a primária após certo número de receitas emitidas.
- `formatoReceita` (String): impressão da receita em formato PDF ou .txt.
- `nCopias` (String): Razão social para pessoa jurídica. Nome do cliente para pessoa física.
- `dataCadastro` (Date): Data do cadastro.
- `dataAtualizacao` (Date): Data da última atualização.
- `login` (String): Login para acesso.
- `senha` (String): Senha para acesso.

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/agronomo/inserir

Content-Type: application/json

```json
{
   "municipio":{
      "idMunicipio":1
   },
   "estado":{
      "idEstado":1
   },
   "empresaSistema":{
      "idEmpresaSistema":1
   },
   "nome":"Fernando usuário teste",
   "cpf":"0000000000",
   "crea":"0000",
   "profissao":"Agronomo",
   "cep":"0000",
   "logradouro":"teste",
   "numero":"s/n",
   "complemento":"casa",
   "nReceitasArt":10,
   "nReceitasMes":4,
   "ultimaReceita":1,
   "ativo":true,
   "buscaArt":true,
   "artPrimaria":"222",
   "artSecundaria":"333",
   "formatoReceita":1,
   "nCopias":1,
   "dataCadastro":"2016-05-09",
   "dataAtualizacao":"2016-05-09",
   "login":"fernando",
   "senha":"123456"
}
```

### Retorno

- `idAgronomo` (Integer): ID do agrônomo.
- `dataCadastro` (Date): Data do cadastro.
- `mensagem` (String): Mensagem de alerta.

```json
{
  "sucesso": {
    "idAgronomo": 18,
    "dataCadastro": "2016-05-08",
    "mensagem": "Agronômo cadastrado com sucesso!"
  }
}
```