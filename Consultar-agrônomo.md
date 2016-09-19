A consulta de produto oferece ao usuário 2 serviços para obter as informações, os quais são:

### URLs

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/todos

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/agronomo?idAgronomo=1

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/cpf?cpf=00000000000

## Parâmetros

- `idAgronômo`: ID do agrônomo.
- `cpf`: CPF do agrônomo.

### Retorno
- `idAgronomo` (String) ID do agrônomo
- `nomeMunicipio` (String) Município
- `nomeEstado` (String) Estado
- `nome` (String) Nome do agrônomo
- `cpf` (String) CPF do agrônomo
- `crea` (String) CREA do agrônomo
- `profissao` (String) Profissão do agrônomo
- `cep` (String) CEP do endereço
- `logradouro` (String) Endereço
- `numero` (String) Número do endereço
- `complemento` (String) Complemento do endereço
- `nReceitasArt` (Integer) Número de receitas por art
- `nReceitasMes` (Integer) Número de receita ao mês
- `ultimaReceita` (Integer) Número da ultima receita
- `ativo` (boolean) flag para registro ativo/inativo 
- `buscaArt` (boolean) flag para busca por art
- `artPrimaria` (Integer) Número da art primária
- `artSecundaria` (Integer) Número da art secundária
- `formatoReceita` (String) Formato da receita
- `nCopias` (Integer) Número de cópias
- `receitaArtDisponivel` (Integer) Quantidade de receitas disponíveis por ART.
### Exemplos
- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/todos
```json
[
   {
      "idAgronomo":2,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"Teste",
      "cpf":"402.230.547-98",
      "crea":"292948349389",
      "profissao":"Agronomo",
      "cep":"82800-000",
      "logradouro":"BR",
      "numero":"2",
      "complemento":"Casa",
      "nReceitasArt":20,
      "nReceitasMes":5,
      "ultimaReceita":2,
      "ativo":true,
      "buscaArt":true,
      "artPrimaria":"1",
      "artSecundaria":"2",
      "formatoReceita":1,
      "nCopias":2,
      "receitaArtDisponivel": 43
   },
   {
      "idAgronomo":3,
      "nomeMunicipio":"Mandirituba",
      "nomeEstado":"Paraná",
      "nome":"Fernando José",
      "cpf":"000.000.000-00",
      "crea":"111111111111",
      "profissao":"Agronomo",
      "cep":"00000-000",
      "logradouro":"Br",
      "numero":"12",
      "complemento":"br",
      "nReceitasArt":1,
      "nReceitasMes":1,
      "ultimaReceita":11,
      "ativo":true,
      "artPrimaria":"1",
      "artSecundaria":"1",
     "receitaArtDisponivel": 43
  }
]
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/agronomo?idAgronomo=1
```json
[
   {
      "idAgronomo":7,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"AGRÔNOMO MARCOS TESTE",
      "cpf":"0000000000",
      "crea":"111.222/D",
      "profissao":"ENGENHEIRO AGRÔNOMO",
      "cep":"89218-570",
      "logradouro":"RUA DAS PALMEIRAS",
      "numero":"s/n",
      "complemento":"SITIO",
      "nReceitasArt":300,
      "nReceitasMes":300,
      "ultimaReceita":1,
      "ativo":true,
      "buscaArt":true,
      "artPrimaria":"20161111",
      "artSecundaria":"2017111",
      "formatoReceita":1,
      "nCopias":1,
      "dataCadastro":"2016-05-30",
      "dataAtualizacao":"2016-05-30",
      "receitaArtDisponivel": 43
   }
]
```

- GET http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/agronomo/consultar/cpf?cpf=00000000000
```json
[
   {
      "idAgronomo":7,
      "nomeMunicipio":"Alta Floresta D\u0027Oeste",
      "nomeEstado":"Acre",
      "nome":"AGRÔNOMO MARCOS TESTE",
      "cpf":"0000000000",
      "crea":"111.222/D",
      "profissao":"ENGENHEIRO AGRÔNOMO",
      "cep":"89218-570",
      "logradouro":"RUA DAS PALMEIRAS",
      "numero":"s/n",
      "complemento":"SITIO",
      "nReceitasArt":300,
      "nReceitasMes":300,
      "ultimaReceita":1,
      "ativo":true,
      "buscaArt":true,
      "artPrimaria":"20161111",
      "artSecundaria":"2017111",
      "formatoReceita":1,
      "nCopias":1,
      "dataCadastro":"2016-05-30",
      "dataAtualizacao":"2016-05-30",
      "receitaArtDisponivel": 43
   }
]
```

