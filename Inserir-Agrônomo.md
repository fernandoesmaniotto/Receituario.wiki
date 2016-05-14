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
- `nome` (String: 100) (__obrigatório__): Nome do agronomo.
- `cpf` (String: 15) (__obrigatório__): CPF do agronomo.
- `crea` (String: 45) (__obrigatório__): Número do CREA do agronomo.
- `profissao` (String: 45): Profissão do agronomo.
- `cep` (String: 10): CEP do endereço do agronomo.
- `logradouro` (String: 100) : Descrição do endereço do agronomo.
- `numero` (String: 10) : Número do endereço.
- `complemento` (String: 20): Complemento do endereço.
- `nReceitasArt` (Integer): Quantidade de receitas por ART.
- `nReceitasMes` (Integer): Quantidade de receitas por mês.
- `ultimaReceita` (Integer): ID da ultima receita emitida.
- `ativo` (boolean): Determina se o cadastro esta ativo ou não.
- `buscaArt` (String) 
- `artPrimaria` (String)
- `artSecundaria` (String)
- `formatoReceita` (String): 
- `nCopias` (String: 100) (__obrigatório__): Razão social para pessoa jurídica. Nome do cliente para pessoa física.
- `dataCadastro` (Date): Data do cadastro.
- `dataAtualizacao` (Date): Data da última atualização.
- `login` (String 40) (__obrigatório__): Login para acesso.
- `senha` (String: 100) (__obrigatório__): Senha para acesso.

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