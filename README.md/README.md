# Consulta CEP API - n8n

Projeto desenvolvido utilizando n8n para consulta de CEP através da API ViaCEP.

## Objetivo

Receber um CEP através de um endpoint HTTP e retornar informações padronizadas de endereço.

## Tecnologias Utilizadas

* n8n
* Docker
* Webhook
* HTTP Request
* ViaCEP

## Endpoint

Método:

GET

Exemplo:

/cep/01001000

## Exemplo de Retorno

{
"cep": "01001-000",
"logradouro": "Praça da Sé",
"bairro": "Sé",
"cidade": "São Paulo",
"uf": "SP"
}

## Fluxo

Webhook
→ Consulta ViaCEP
→ Tratamento dos dados
→ Resposta padronizada

## Funcionalidades

* Consulta CEP em tempo real
* Consumo de API REST
* Transformação dos dados
* Resposta simplificada em JSON

## Autor

Jefferson Sousa
