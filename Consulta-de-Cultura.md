Serviço para consulta de Culturas

A API do Receituário Agronômico oferece dois serviços para consulta de culturas, os quais são:

Consultar todos as culturas
A consulta de todos os culturas retorna uma lista de todos os culturas cadastradas na base do Receituário, através da URL: http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/todos?chave=123 é possível obter as informações. Observe que é necessário passar o parâmetro CHAVE, o valor desse parâmetro é fornecido ao cliente, o qual é usado para validar cada consulta realizada nos serviços.

Consultar cultura por nome 
A consulta de cultura por nome funciona da mesma maneira que a consulta de todos os produtos, porém neste caso teremos dois parâmetros a serem passados, que são: CHAVE e nomeCultura, através da URL: http://158.69.42.127/Integracao/receituario/api/v1/cultura/consultar/nome?chave=123&nomeCultura=Abacate é possível obter a informação sobre o produto especifico, o nomeCultura referencia o nome comum da cultura.

Consultar cultura por produto

A consulta de cultura por produto, oferece um mecanismo para que o usuário possa obter informações de culturas por produto, através da URL: http://158.69.42.127/Integracao/receituario/api/v1/alvo/consultar/cultura/produto?chave=123&idCultura=12&idProduto=1, é possível obter as informações, no caso além do parâmetro CHAVE é necessário o usuário passar o id do produto, lembrando que esse id é o campo chave da tabela de produto da base do Receituário.

Retorno consulta de todos as culturas 

Observe o resultado da consulta de todas as culturas:

{

   "cultura": [

      {

         "idCultura": 1,

         "nomeComum": "Abacate",

         "nomeCientifico": "Persea americana Mill.",

         "codSiagro": 17

      },

      {

         "idCultura": 2,

         "nomeComum": "Abacaxi",

         "nomeCientifico": "Ananas comosus",

         "codSiagro": 18

      },

      {

         "idCultura": 3,

         "nomeComum": "Abóbora",

         "nomeCientifico": "Cucurbita spp.",

         "codSiagro": 19

      },

      {

         "idCultura": 4,

         "nomeComum": "Abobrinha",

         "nomeCientifico": "Cucurbita pepo",

         "codSiagro": 22

      },

      {

         "idCultura": 5,

         "nomeComum": "Acelga",

         "nomeCientifico": "Beta vulgaris L.",

         "codSiagro": 0

      },

      {

         "idCultura": 6,

         "nomeComum": "Acerola",

         "nomeCientifico": "Malpighia glabra L.",

         "codSiagro": 0

      },

      {

         "idCultura": 7,

         "nomeComum": "Aipo",

         "nomeCientifico": "Apium graveolens L.",

         "codSiagro": 673

      },

      {

         "idCultura": 8,

         "nomeComum": "Álamo",

         "nomeCientifico": "Populus sp.",

         "codSiagro": 671

      },

      {

         "idCultura": 9,

         "nomeComum": "Alcachofra",

         "nomeCientifico": "Cynara scolymus L.",

         "codSiagro": 0

      },

      {

         "idCultura": 10,

         "nomeComum": "Alface",

         "nomeCientifico": "Lactuca sativa L.",

         "codSiagro": 41

      },

      {

         "idCultura": 11,

         "nomeComum": "Alfafa",

         "nomeCientifico": "Medicago sativa",

         "codSiagro": 42

      },

      {

         "idCultura": 12,

         "nomeComum": "Algodão",

         "nomeCientifico": "Gossypium hirsutum L.",

         "codSiagro": 46

      },

      {

         "idCultura": 13,

         "nomeComum": "Algodão - cultivar CNPA/ITA-90",

         "nomeCientifico": "Gossypium hirsutum L.",

         "codSiagro": 706

      },

      {

         "idCultura": 14,

         "nomeComum": "Algodão - Liberty Link",

         "nomeCientifico": "Gossypium hirsutum L.",

         "codSiagro": 718

      },

      {

         "idCultura": 15,

         "nomeComum": "Alho",

         "nomeCientifico": "Allium sativum Linn.",

         "codSiagro": 47

      },

      {

         "idCultura": 16,

         "nomeComum": "Alho-poró",

         "nomeCientifico": "Allium porrum L.",

         "codSiagro": 48

      },

      {

         "idCultura": 17,

         "nomeComum": "Almeirão",

         "nomeCientifico": "Cichorium intybus L.",

         "codSiagro": 714

      },

      {

         "idCultura": 18,

         "nomeComum": "Ameixa",

         "nomeCientifico": "Prunus sp.",

         "codSiagro": 59

      },

      {

         "idCultura": 19,

         "nomeComum": "Amendoim",

         "nomeCientifico": "Arachis hypogaea L.",

         "codSiagro": 60

      },

      {

         "idCultura": 20,

         "nomeComum": "Antúrio",

         "nomeCientifico": "Anthurium sp.",

         "codSiagro": 71

      },

      {

         "idCultura": 21,

         "nomeComum": "Áreas não cultivadas",

         "nomeCientifico": "Áreas não cultivadas",

         "codSiagro": 709

      },

      {

         "idCultura": 22,

         "nomeComum": "Armazém / Depósitos",

         "nomeCientifico": "Armazém / Depósitos",

         "codSiagro": 627

      },

      {

         "idCultura": 23,

         "nomeComum": "Araçá",

         "nomeCientifico": "Psidium sp.",

         "codSiagro": 0

      },

      {

         "idCultura": 24,

         "nomeComum": "Arroz",

         "nomeCientifico": "Oryza sativa L.",

         "codSiagro": 78

      },

      {

         "idCultura": 25,

         "nomeComum": "Arroz Irrigado",

         "nomeCientifico": "Oryza sativa L.",

         "codSiagro": 659

      },

      {

         "idCultura": 26,

         "nomeComum": "Aspargo",

         "nomeCientifico": "Asparagus sp.",

         "codSiagro": 87

      },

      {

         "idCultura": 27,

         "nomeComum": "Aveia",

         "nomeCientifico": "Avena sativa L.",

         "codSiagro": 93

      },

      {

         "idCultura": 28,

         "nomeComum": "Aveia-preta",

         "nomeCientifico": "Avena strigosa Schreb.",

         "codSiagro": 667

      },

      {

         "idCultura": 29,

         "nomeComum": "Azaléia",

         "nomeCientifico": "Rhododendron sp.",

         "codSiagro": 95

      },

      {

         "idCultura": 30,

         "nomeComum": "Azevém",

         "nomeCientifico": "Lolium multiflorum L.",

         "codSiagro": 97

      },

      {

         "idCultura": 31,

         "nomeComum": "Banana",

         "nomeCientifico": "Musa spp.",

         "codSiagro": 102

      },

      {

         "idCultura": 32,

         "nomeComum": "Batata",

         "nomeCientifico": "Solanum tuberosum L.",

         "codSiagro": 104

      },

      {

         "idCultura": 33,

         "nomeComum": "Batata-doce",

         "nomeCientifico": "Ipomoea batatas L.",

         "codSiagro": 0

      },

      {

         "idCultura": 34,

         "nomeComum": "Begônia",

         "nomeCientifico": "Begonia sp.",

         "codSiagro": 109

      },

      {

         "idCultura": 35,

         "nomeComum": "Berinjela",

         "nomeCientifico": "Solanum melongena L.",

         "codSiagro": 113

      },

      {

         "idCultura": 36,

         "nomeComum": "Beterraba",

         "nomeCientifico": "Beta vulgaris L.",

         "codSiagro": 116

      },

      {

         "idCultura": 37,

         "nomeComum": "Brócolis",

         "nomeCientifico": "Brassica oleracea L.",

         "codSiagro": 124

      },

      {

         "idCultura": 38,

         "nomeComum": "Cacau",

         "nomeCientifico": "Theobroma cacao L.",

         "codSiagro": 651

      },

      {

         "idCultura": 39,

         "nomeComum": "Café",

         "nomeCientifico": "Coffea spp.",

         "codSiagro": 139

      },

      {

         "idCultura": 40,

         "nomeComum": "Caju",

         "nomeCientifico": "Anacardium occidentale",

         "codSiagro": 649

      },

      {

         "idCultura": 41,

         "nomeComum": "Camomila",

         "nomeCientifico": "Matricaria chamomilla",

         "codSiagro": 150

      },

      {

         "idCultura": 42,

         "nomeComum": "Camélia",

         "nomeCientifico": "Camellia japonica",

         "codSiagro": 0

      },

      {

         "idCultura": 43,

         "nomeComum": "Cana-de-açúcar",

         "nomeCientifico": "Saccharum officinarum L.",

         "codSiagro": 155

      },

      {

         "idCultura": 44,

         "nomeComum": "Canola",

         "nomeCientifico": "Brassica napus L.",

         "codSiagro": 157

      },

      {

         "idCultura": 45,

         "nomeComum": "Caqui",

         "nomeCientifico": "Diospyros kaki",

         "codSiagro": 171

      },

      {

         "idCultura": 46,

         "nomeComum": "Cebola",

         "nomeCientifico": "Allium cepa L.",

         "codSiagro": 177

      },

      {

         "idCultura": 47,

         "nomeComum": "Cebolinha",

         "nomeCientifico": "Allium schoenoprasum L.",

         "codSiagro": 178

      },

      {

         "idCultura": 48,

         "nomeComum": "Cenoura",

         "nomeCientifico": "Daucus carota L.",

         "codSiagro": 186

      },

      {

         "idCultura": 49,

         "nomeComum": "Centeio",

         "nomeCientifico": "Secale cereale L.",

         "codSiagro": 0

      },

      {

         "idCultura": 50,

         "nomeComum": "Cevada",

         "nomeCientifico": "Hordeum vulgareL.",

         "codSiagro": 192

      },

      {

         "idCultura": 51,

         "nomeComum": "Chá",

         "nomeCientifico": "Camellia sinensis (L.) Kuntze.",

         "codSiagro": 630

      },

      {

         "idCultura": 52,

         "nomeComum": "Chicória",

         "nomeCientifico": "Cichorium endivia L.",

         "codSiagro": 194

      },

      {

         "idCultura": 53,

         "nomeComum": "Chuchu",

         "nomeCientifico": "Sechium edule Sw.",

         "codSiagro": 0

      },

      {

         "idCultura": 54,

         "nomeComum": "Citros",

         "nomeCientifico": "Citrus spp.",

         "codSiagro": 634

      },

      {

         "idCultura": 55,

         "nomeComum": "Côco",

         "nomeCientifico": "Cocos nucifera",

         "codSiagro": 203

      },

      {

         "idCultura": 56,

         "nomeComum": "Coentro",

         "nomeCientifico": "Coriandrum sativum L.",

         "codSiagro": 0

      },

      {

         "idCultura": 57,

         "nomeComum": "Couve",

         "nomeCientifico": "Brassica oleracea L. var. acephala",

         "codSiagro": 218

      },

      {

         "idCultura": 58,

         "nomeComum": "Couve-flor",

         "nomeCientifico": "Brassica oleracea L. var. botritys",

         "codSiagro": 227

      },

      {

         "idCultura": 59,

         "nomeComum": "Cravo",

         "nomeCientifico": "Dianthus sp.",

         "codSiagro": 239

      },

      {

         "idCultura": 60,

         "nomeComum": "Crisântemo",

         "nomeCientifico": "Dendratherma sp.",

         "codSiagro": 250

      },

      {

         "idCultura": 61,

         "nomeComum": "Cupim-de-montículo",

         "nomeCientifico": "Cornitermes sp.",

         "codSiagro": 638

      },

      {

         "idCultura": 62,

         "nomeComum": "Dália",

         "nomeCientifico": "Dahlia sp.",

         "codSiagro": 255

      },

      {

         "idCultura": 63,

         "nomeComum": "Damasco",

         "nomeCientifico": "Prunus armeniaca L.",

         "codSiagro": 0

      },

      {

         "idCultura": 64,

         "nomeComum": "Dendê",

         "nomeCientifico": "Elaeis guineensis Jacq.",

         "codSiagro": 732

      },

      {

         "idCultura": 65,

         "nomeComum": "Erva-mate",

         "nomeCientifico": "Ilex paraguariensis St. Hilaire",

         "codSiagro": 730

      },

      {

         "idCultura": 66,

         "nomeComum": "Ervilha",

         "nomeCientifico": "Pisum sativum L.",

         "codSiagro": 699

      },

      {

         "idCultura": 67,

         "nomeComum": "Espinafre",

         "nomeCientifico": "Spinacea oleracea L. ",

         "codSiagro": 0

      },

      {

         "idCultura": 68,

         "nomeComum": "Eucalipto",

         "nomeCientifico": "Eucalyptus sp.",

         "codSiagro": 286

      },

      {

         "idCultura": 69,

         "nomeComum": "Farelo-de-soja",

         "nomeCientifico": "Farelo-de-soja",

         "codSiagro": 731

      },

      {

         "idCultura": 70,

         "nomeComum": "Farinha",

         "nomeCientifico": "Farinha",

         "codSiagro": 644

      },

      {

         "idCultura": 71,

         "nomeComum": "Feijão",

         "nomeCientifico": "Phaseolus vulgaris L.",

         "codSiagro": 292

      },

      {

         "idCultura": 72,

         "nomeComum": "Feijão-vagem",

         "nomeCientifico": "Phaseolus vulgaris L.",

         "codSiagro": 298

      },

      {

         "idCultura": 73,

         "nomeComum": "Figo",

         "nomeCientifico": "Ficus carica L.",

         "codSiagro": 303

      },

      {

         "idCultura": 74,

         "nomeComum": "Fruta-de-conde",

         "nomeCientifico": "Annona squamosa L.",

         "codSiagro": 0

      },

      {

         "idCultura": 75,

         "nomeComum": "Fumo",

         "nomeCientifico": "Nicotiana tabacum L.",

         "codSiagro": 313

      },

      {

         "idCultura": 76,

         "nomeComum": "Gérbera",

         "nomeCientifico": "Gerbera jamesonii",

         "codSiagro": 323

      },

      {

         "idCultura": 77,

         "nomeComum": "Girassol ",

         "nomeCientifico": "Helianthus annuus L.",

         "codSiagro": 327

      },

      {

         "idCultura": 78,

         "nomeComum": "Gladíolo",

         "nomeCientifico": "Gladiolus sp.",

         "codSiagro": 328

      },

      {

         "idCultura": 79,

         "nomeComum": "Goiaba",

         "nomeCientifico": "Psidium guajava L.",

         "codSiagro": 334

      },

      {

         "idCultura": 80,

         "nomeComum": "Gramados",

         "nomeCientifico": "Gramados",

         "codSiagro": 650

      },

      {

         "idCultura": 81,

         "nomeComum": "Grãos Armazenados",

         "nomeCientifico": "Grãos armazenados",

         "codSiagro": 652

      },

      {

         "idCultura": 82,

         "nomeComum": "Graviola",

         "nomeCientifico": "Annona muricata L. ",

         "codSiagro": 0

      },

      {

         "idCultura": 83,

         "nomeComum": "Guaraná",

         "nomeCientifico": "Paullinia cupana Kunth.",

         "codSiagro": 0

      },

      {

         "idCultura": 84,

         "nomeComum": "Inhame",

         "nomeCientifico": "Dioscorea sp.",

         "codSiagro": 0

      },

      {

         "idCultura": 85,

         "nomeComum": "Jiló",

         "nomeCientifico": "Solanum gilo Raddi.",

         "codSiagro": 368

      },

      {

         "idCultura": 86,

         "nomeComum": "Kiwi",

         "nomeCientifico": "Actinidia sp.",

         "codSiagro": 369

      },

      {

         "idCultura": 87,

         "nomeComum": "Laranja",

         "nomeCientifico": "Citrus aurantium",

         "codSiagro": 373

      },

      {

         "idCultura": 88,

         "nomeComum": "Limão",

         "nomeCientifico": "Citrus limon",

         "codSiagro": 383

      },

      {

         "idCultura": 89,

         "nomeComum": "Maçã",

         "nomeCientifico": "Malus domestica Borkh.",

         "codSiagro": 398

      },

      {

         "idCultura": 90,

         "nomeComum": "Macadâmia",

         "nomeCientifico": "Macadamia integrifolia",

         "codSiagro": 0

      },

      {

         "idCultura": 91,

         "nomeComum": "Mamão",

         "nomeCientifico": "Carica papaya L.",

         "codSiagro": 403

      },

      {

         "idCultura": 92,

         "nomeComum": "Mamona",

         "nomeCientifico": "Ricinus communis L. ",

         "codSiagro": 404

      },

      {

         "idCultura": 93,

         "nomeComum": "Mandioca",

         "nomeCientifico": "Manihot esculenta Crantz.",

         "codSiagro": 405

      },

      {

         "idCultura": 94,

         "nomeComum": "Mandioquinha-salsa",

         "nomeCientifico": "Arracacia xanthorrhiza Banc.",

         "codSiagro": 406

      },

      {

         "idCultura": 95,

         "nomeComum": "Manga",

         "nomeCientifico": "Mangifera indica L.",

         "codSiagro": 407

      },

      {

         "idCultura": 96,

         "nomeComum": "Maracujá",

         "nomeCientifico": "Passiflora spp.",

         "codSiagro": 410

      },

      {

         "idCultura": 97,

         "nomeComum": "Marmelo",

         "nomeCientifico": "Cydonia oblonga Mill.",

         "codSiagro": 416

      },

      {

         "idCultura": 98,

         "nomeComum": "Melancia",

         "nomeCientifico": "Citrullus lanatus",

         "codSiagro": 421

      },

      {

         "idCultura": 99,

         "nomeComum": "Melão",

         "nomeCientifico": "Cucumis melo L.",

         "codSiagro": 422

      },

      {

         "idCultura": 100,

         "nomeComum": "Milheto",

         "nomeCientifico": "Pennisetum americanum L.",

         "codSiagro": 427

      },

      {

         "idCultura": 101,

         "nomeComum": "Milho",

         "nomeCientifico": "Zea mays L.",

         "codSiagro": 428

      },

      {

         "idCultura": 102,

         "nomeComum": "Milho Geneticamente Modificado",

         "nomeCientifico": "Zea mays L.",

         "codSiagro": 724

      },

      {

         "idCultura": 103,

         "nomeComum": "Milho - Liberty Link",

         "nomeCientifico": "Zea mays L.",

         "codSiagro": 717

      },

      {

         "idCultura": 104,

         "nomeComum": "Morango",

         "nomeCientifico": "Fragaria sp.",

         "codSiagro": 438

      },

      {

         "idCultura": 105,

         "nomeComum": "Mostarda",

         "nomeCientifico": "Brassica juncea (L.) Coss.",

         "codSiagro": 0

      },

      {

         "idCultura": 106,

         "nomeComum": "Nabo",

         "nomeCientifico": "Brassica rapa var. rapa (L.) Thell.",

         "codSiagro": 449

      },

      {

         "idCultura": 107,

         "nomeComum": "Nectarina",

         "nomeCientifico": "Prunus persica",

         "codSiagro": 625

      },

      {

         "idCultura": 108,

         "nomeComum": "Nêspera",

         "nomeCientifico": "Eriobotrya japonica Lindl.",

         "codSiagro": 452

      },

      {

         "idCultura": 109,

         "nomeComum": "Noz Pecã",

         "nomeCientifico": "Carya illinoensis (Wang.) K.",

         "codSiagro": 686

      },

      {

         "idCultura": 110,

         "nomeComum": "Oliveira",

         "nomeCientifico": "Olea europaea L.",

         "codSiagro": 456

      },

      {

         "idCultura": 111,

         "nomeComum": "Orquídeas diversas",

         "nomeCientifico": "Orchidaceae",

         "codSiagro": 711

      },

      {

         "idCultura": 112,

         "nomeComum": "Palma forrageira",

         "nomeCientifico": "Opuntia ficus indica Mill.",

         "codSiagro": 725

      },

      {

         "idCultura": 113,

         "nomeComum": "Pastagens",

         "nomeCientifico": "Pastagens",

         "codSiagro": 701

      },

      {

         "idCultura": 114,

         "nomeComum": "Pepino",

         "nomeCientifico": "Cucumis sativus L.",

         "codSiagro": 468

      },

      {

         "idCultura": 115,

         "nomeComum": "Pêra",

         "nomeCientifico": "Pyrus communis",

         "codSiagro": 469

      },

      {

         "idCultura": 116,

         "nomeComum": "Pêssego",

         "nomeCientifico": "Prunus persica",

         "codSiagro": 624

      },

      {

         "idCultura": 117,

         "nomeComum": "Petúnia",

         "nomeCientifico": "Petunia sp.",

         "codSiagro": 0

      },

      {

         "idCultura": 118,

         "nomeComum": "Philodendron",

         "nomeCientifico": "Philodendron sp.",

         "codSiagro": 0

      },

      {

         "idCultura": 119,

         "nomeComum": "Pimenta",

         "nomeCientifico": "Capsicum spp.",

         "codSiagro": 0

      },

      {

         "idCultura": 120,

         "nomeComum": "Pimenta-do-reino",

         "nomeCientifico": "Piper nigrum L.",

         "codSiagro": 703

      },

      {

         "idCultura": 121,

         "nomeComum": "Pimentão",

         "nomeCientifico": "Capsicum annuum L.",

         "codSiagro": 477

      },

      {

         "idCultura": 122,

         "nomeComum": "Pinus",

         "nomeCientifico": "Pinus sp.",

         "codSiagro": 481

      },

      {

         "idCultura": 123,

         "nomeComum": "Poinsétia",

         "nomeCientifico": "Euphorbia pulcherrima",

         "codSiagro": 692

      },

      {

         "idCultura": 124,

         "nomeComum": "Quiabo",

         "nomeCientifico": "Abelmoschus esculentus (L.) Moench.",

         "codSiagro": 494

      },

      {

         "idCultura": 125,

         "nomeComum": "Rabanete",

         "nomeCientifico": "Raphanus sativus L.",

         "codSiagro": 0

      },

      {

         "idCultura": 126,

         "nomeComum": "Repolho",

         "nomeCientifico": "Brassica oleracea L. var. capitata",

         "codSiagro": 502

      },

      {

         "idCultura": 127,

         "nomeComum": "Romã",

         "nomeCientifico": "Punica granatum L.",

         "codSiagro": 0

      },

      {

         "idCultura": 128,

         "nomeComum": "Rosa",

         "nomeCientifico": "Rosa sp.",

         "codSiagro": 506

      },

      {

         "idCultura": 129,

         "nomeComum": "Rúcula",

         "nomeCientifico": "Eruca sativa L.",

         "codSiagro": 0

      },

      {

         "idCultura": 130,

         "nomeComum": "Samambaia",

         "nomeCientifico": "Espécies diversas",

         "codSiagro": 0

      },

      {

         "idCultura": 131,

         "nomeComum": "Seringueira",

         "nomeCientifico": "Hevea brasiliensis L.",

         "codSiagro": 712

      },

      {

         "idCultura": 132,

         "nomeComum": "Soja",

         "nomeCientifico": "Glycine max (L.) Merr.",

         "codSiagro": 531

      },

      {

         "idCultura": 133,

         "nomeComum": "Soja Geneticamente Modificada",

         "nomeCientifico": "Glycine max (L.) Merr.",

         "codSiagro": 721

      },

      {

         "idCultura": 134,

         "nomeComum": "Sorgo",

         "nomeCientifico": "Sorghum bicolor (L.) Moench.",

         "codSiagro": 533

      },

      {

         "idCultura": 135,

         "nomeComum": "Tomate",

         "nomeCientifico": "Lycopersicon esculentum Mill.",

         "codSiagro": 547

      },

      {

         "idCultura": 136,

         "nomeComum": "Tratamento de solo",

         "nomeCientifico": "Tratamento de solo",

         "codSiagro": 675

      },

      {

         "idCultura": 137,

         "nomeComum": "Trigo",

         "nomeCientifico": "Triticum aestivum L.",

         "codSiagro": 560

      },

      {

         "idCultura": 138,

         "nomeComum": "Triticale",

         "nomeCientifico": "Triticosecale Wittma",

         "codSiagro": 561

      },

      {

         "idCultura": 139,

         "nomeComum": "Tulipa",

         "nomeCientifico": "Tulipa gesneriana",

         "codSiagro": 562

      },

      {

         "idCultura": 140,

         "nomeComum": "Uva",

         "nomeCientifico": "Vitis vinifera L.",

         "codSiagro": 678

      },

      {

         "idCultura": 141,

         "nomeComum": "Violeta",

         "nomeCientifico": "Saintpaulia sp.",

         "codSiagro": 580

      },

      {

         "idCultura": 142,

         "nomeComum": "não definido",

         "nomeCientifico": "Não definido",

         "codSiagro": 600

      },

      {

         "idCultura": 143,

         "nomeComum": "Todas",

         "nomeCientifico": "Todas",

         "codSiagro": 674

      }

   ]

}

Retorno consulta cultura por nome

Observe o retorno abaixo:

{

   "cultura": [

      {

         "idCultura": 1,

         "nomeComum": "Abacate",

         "nomeCientifico": "Persea americana Mill.",

         "codSiagro": 17

      }

   ]

}

Retorno consulta cultura por produto

Observe o retorno da consulta

{

   "cultura": [

      {

         "idCultura": 12,

         "nomeComum": "Algodão"

      },

      {

         "idCultura": 71,

         "nomeComum": "Feijão"

      },

      {

         "idCultura": 132,

         "nomeComum": "Soja"

      },

      {

         "idCultura": 137,

         "nomeComum": "Trigo"

      }

   ]

}