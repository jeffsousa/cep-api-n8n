# Consulta CEP API - n8n

Projeto desenvolvido em n8n para consulta de CEP utilizando a API pública ViaCEP.

## Objetivo

Receber um CEP através de um endpoint HTTP e retornar informações padronizadas de endereço.

## Tecnologias Utilizadas

* n8n
* Docker
* Webhook
* HTTP Request
* ViaCEP
* GitHub

## Endpoint

Método:

GET

Exemplo:

/cep/01001000

## Exemplo de Retorno

```json
{
  "cep": "01001-000",
  "logradouro": "Praça da Sé",
  "bairro": "Sé",
  "cidade": "São Paulo",
  "uf": "SP"
}
```

## Fluxo

Webhook
→ Consulta ViaCEP
→ Tratamento dos dados
→ Resposta padronizada

## Funcionalidades

* Consulta CEP em tempo real
* Consumo de API REST
* Transformação de dados
* Resposta JSON simplificada

## Autor

Jefferson Sousa
