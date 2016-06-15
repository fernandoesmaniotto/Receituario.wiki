A API do Receituário Agronômico oferece um serviço para atualização de agrônomo na base de dados do Receituário.

<!--
## POST Agrônomo
-->

### URLs

- POST http://158.69.42.127/Integracao/receituario/api/v1/agronomo/atualizar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `idMunicipio` (Integer) (__obrigatório__): ID do município.
- `idEstado` (Integer) (__obrigatório__): ID do estado.
- `idEmpresaSistema` (Integer) (__obrigatório__): ID da empresa cadastrada.
- `nome` (String) (__obrigatório__): Nome do agrônomo.
- `cpf` (String) (__obrigatório__): CPF do agrônomo.
- `crea` (String) (__obrigatório__): Número do CREA do agrônomo.
- `profissao` (String) (__obrigatório__): Profissão do agrônomo.
- `cep` (String) (__obrigatório__): CEP do endereço do agrônomo.
- `logradouro` (String) : Descrição do endereço do agrônomo.
- `numero` (String) : Número do endereço.
- `complemento` (String): Complemento do endereço.
- `nReceitasArt` (Integer): Quantidade de receitas por ART.
- `nReceitasMes` (Integer): Quantidade de receitas por mês.
- `ultimaReceita` (Integer) (__obrigatório__): Valor sequencial da receita emitida.
- `ativo` (boolean): Determina se o cadastro esta ativo ou não.
- `buscaArt` (String): campo desabilitado
- `artPrimaria` (String): Número de ART utilizada na emissão das Receitas Agro.
- `artSecundaria` (String): Número de ART que substitui a primária após certo número de receitas emitidas.
- `formatoReceita` (String): impressão da receita em formato PDF ou .txt.
- `nCopias` (String): Quantidade de cópias da receita.
- `dataCadastro` (Date): Data do cadastro.
- `dataAtualizacao` (Date): Data da última atualização.
- `login` (String): Login para acesso.
- `senha` (String): Senha para acesso.

### Exemplo

- POST http://158.69.42.127/Integracao/receituario/api/v1/agronomo/atualizar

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
   "idAgronomo": 1,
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
    "idAgronomo": 1,
    "dataCadastro": "2016-05-08",
    "mensagem": "Agronômo atualizado com sucesso!"
  }
}
```