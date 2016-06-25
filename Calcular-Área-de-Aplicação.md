A API do Receituário Agronômico oferece uma forma para o usuário obter o calculo da área de aplicação.

### URLs

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/calcular-area-aplicacao?chave=123&idUnidadeDose=20&qtdeAdquirir=10&nAplicacao=1&dose=40&volumeCalda=800

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `idUnidadeDose`: ID da unidade da dose.
- `qtdeAdquirir`: Quantidade a adquirir.
- `nAplicacao`: Quantidade de aplicação.
- `volumeCalda`: Valor do volume de calda.

### Retorno

- `area` (Decimal): Valor decimal do cálculo.
- `dataConsulta` (Date): Data da realização da consulta.
- `mensagem` (String): Mensagem de alerta.

## Exemplos

- GET http://api-receituario.jelasticlw.com.br/receituario/api/v1/receita/calcular-area-aplicacao?chave=123&idUnidadeDose=20&qtdeAdquirir=10&nAplicacao=1&dose=40&volumeCalda=800

```json
{
   "sucesso":{
      "area":"31,25",
      "dataConsulta":"2016-06-05",
      "mensagem":"CÃ¡lculo da Ã¡rea realizado com sucesso!"
   }
}
```