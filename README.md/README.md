\# Consulta CEP API - n8n



Projeto desenvolvido utilizando n8n para consulta de endereços através da API ViaCEP.



\## Tecnologias



\* n8n

\* Webhooks

\* REST API

\* JSON

\* ViaCEP



\## Funcionamento



Recebe um CEP pela URL:



GET /cep/{cep}



Exemplo:



GET /cep/01001000



Resposta:



{

"cep": "01001-000",

"logradouro": "Praça da Sé",

"bairro": "Sé",

"cidade": "São Paulo",

"uf": "SP"

}



\## Fluxo



Webhook

↓

HTTP Request (ViaCEP)

↓

Transformação dos dados

↓

Resposta JSON



\## Objetivo



Demonstrar integração entre APIs utilizando n8n, manipulação de dados JSON e construção de endpoints REST.



