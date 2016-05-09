Serviço para consulta de Produtos

A API do Receituário Agronômico oferece dois serviços para consulta de produtos, os quais são:

Consultar todos os produtos
 A consulta de todos os produtos retorna uma lista de todos os produtos cadastrados na base do Receituário, através da URL: http://158.69.42.127/Integracao/receituario/api/v1/produto/consultar/todos?chave=123 é possível obter as informações. Observe que é necessário passar o parâmetro CHAVE, o valor desse parâmetro é fornecido ao cliente, o qual é usado para validar cada consulta realizada nos serviços.

Consultar produto por nome
  A consulta de produto por nome funciona da mesma maneira que a consulta de todos os produtos, porém neste caso teremos dois parâmetros a serem passados, que são: CHAVE e nomeProduto, através da URL: http://158.69.42.127/Integracao/receituario/api/v1/produto/consultar/nome?chave=123&nomeProduto=Locker é possível obter a informação sobre o produto especifico.

Retorno consulta de todos os produtos
   Observe abaixo o resultado da consulta de todos os produtos:

{

   "produto": [

      {

         "idProduto": 1,

         "nomeProduto": "Locker",

         "registroMapa": "14211",

         "ativo": true

      },

      {

         "idProduto": 2,

         "nomeProduto": "Emerald",

         "registroMapa": "12907",

         "ativo": true

      },

      {

         "idProduto": 3,

         "nomeProduto": "Galben-M",

         "registroMapa": "4601",

         "ativo": true

      },

      {

         "idProduto": 4,

         "nomeProduto": "Galileo XL",

         "registroMapa": "15112",

         "ativo": true

      },

      {

         "idProduto": 5,

         "nomeProduto": "Ranman",

         "registroMapa": "5105",

         "ativo": true

      },

      {

         "idProduto": 6,

         "nomeProduto": "Rovral",

         "registroMapa": "878600",

         "ativo": true

      },

      {

         "idProduto": 7,

         "nomeProduto": "Rovral SC",

         "registroMapa": "2208591",

         "ativo": true

      },

      {

         "idProduto": 8,

         "nomeProduto": "Legend 250 SL",

         "registroMapa": "9010",

         "ativo": true

      },

      {

         "idProduto": 9,

         "nomeProduto": "Silwet L-77 AG",

         "registroMapa": "2696",

         "ativo": true

      },

      {

         "idProduto": 10,

         "nomeProduto": "Strada 50 WG",

         "registroMapa": "9312",

         "ativo": true

      },

      {

         "idProduto": 11,

         "nomeProduto": "Capture 400 EC",

         "registroMapa": "3307",

         "ativo": true

      },

      {

         "idProduto": 12,

         "nomeProduto": "Furadan 100 GR",

         "registroMapa": "2088591",

         "ativo": true

      },

      {

         "idProduto": 13,

         "nomeProduto": "Furadan 350 SC",

         "registroMapa": "538591",

         "ativo": true

      },

      {

         "idProduto": 14,

         "nomeProduto": "Fury 200 EW",

         "registroMapa": "7098",

         "ativo": true

      },

      {

         "idProduto": 15,

         "nomeProduto": "Fury 400 EC",

         "registroMapa": "10599",

         "ativo": true

      }

   ]

}

Retorno consulta produto por nome
  Observe abaixo o resultado da consulta de todos os produtos:
{

   "produto": [

      {

         "idProduto": 1,

         "nomeProduto": "Locker",

         "registroMapa": "14211",

         "ativo": true

      }

   ]

}


