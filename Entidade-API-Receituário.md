Estão disponíveis na API as seguinte entidades: ProdutorRural, Agronomo, Receita, ItemReceita, Produto, Cultura e Alvo.

As entidades são formadas por diversas propriedades, e cada propriedade possui um tipo específico. A API realiza a validação dos dados com base nestes tipos de dados, e recusa operações que não estejam de acordo.

Os tipos aceitos são:

    String: sequência de caracteres utf-8, envoltos em aspas duplas. Caso a quantidade de caracteres seja limitada, também é informado a quantidade máxima aceita. Ex: (String: 30) significa que o campo aceita no máximo 30 caracteres.
    Boolean: true ou false.
    Integer: número inteiro.
    Decimal: número com casas decimais, utiliza o "." (ponto) como separador decimal.
    Date: data no formato yyyy-MM-dd.


