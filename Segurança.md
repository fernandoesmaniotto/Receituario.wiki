A segurança dos seus dados é uma das nossas maiores prioridades. Por isso nossa API possui um mecanismo de autenticação que impede que outros usuários tenham acesso e façam qualquer tipo de alteração nas informações dos seus clientes.

Este mecanismo de autenticação é baseado em key. A key é parecidos com uma senha de acesso, mas com a vantagem de serem únicos dentro do sistema. Eles são gerados automaticamente e nunca são repetidos. Desta forma, garantimos que todos os clientes e todas as empresas parceiras possuem um token exclusivo que as identifica.

Ao fazer qualquer operação na API, você deverá enviar a key no headers do comando HTTP:

    key: Identifica a aplicação externa (por exemplo, seu ERP) que está se conectando.
   
Ao receber essa key de acesso, será sua responsabilidade guardar em segurança, para garantir que ninguém fora da sua empresa tenha acesso aos dados.
