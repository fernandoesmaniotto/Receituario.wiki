A API do Receituário Agronômico oferece uma forma para o usuário obter o calculo da área de aplicação.

### URLs

- GET http://158.69.42.127/Integracao/receituario/api/v1/receita/calcular-area-aplicacao?chave=123&valorUnidade=100&valorHectare=100&valorUnidadeHectare=100

## Parâmetros

- `chave`: A chave é fornecida pelos administradores da API do Receituário
- `valorUnidade`: 
- `valorHectare`: 
- `valorUnidadeHectare`:

### Retorno

- `valor` (Decimal): Valor decimal do calculo.

## Exemplos

- GET http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/todos?chave=123
```json
1000
```