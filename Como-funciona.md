Basicamente o acesso a base de dados do Receituário é feita através de requisições GET ou POST a uma determinada URL. Dentre as Entidades utilizadas estão: PRODUTO, CULTURA, PRAGA, RECEITA, ITEMRECEITA, ITEMPRODUTO, AGRONOMO, PRODUTORRURAL, as requisições feitas podem realizar as operações de: consulta, atualização e inserção de dados na base do Receituário. Por exemplo, a consulta de produtos possui a URL:

 http://api-receituario.cloudapp.net/Homologacao/receituario/api/v1/produto/consultar/nome?nomeProduto=Locker

ao fazer a requisição GET para esta URL o usuário deve informar o nomeProduto.