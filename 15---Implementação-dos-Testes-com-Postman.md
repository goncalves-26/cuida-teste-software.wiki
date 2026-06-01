# Implementação dos Testes com Postman

## Ferramenta Utilizada

**Postman**

---

## Objetivo

O Postman foi utilizado para realizar testes manuais na API do sistema **CUIDA+**, permitindo validar o funcionamento dos endpoints, das requisições enviadas e das respostas retornadas pelo servidor.

---

## Processo de Implementação

* Criação da coleção **CUIDA+ API Tests** no Postman;
* Organização dos endpoints da API em categorias;
* Configuração das requisições HTTP (GET, POST, PUT e DELETE);
* Definição dos cabeçalhos necessários, como `Content-Type: application/json`;
* Envio de requisições utilizando diferentes conjuntos de dados;
* Validação dos códigos de resposta e das mensagens retornadas pela API.

---

## Caso de Teste Implementado

### Login de Usuário

**Endpoint:** `/api/login`
**Método:** `POST`

#### Corpo da Requisição

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}
```

#### Validações Realizadas

* Verificação do retorno do status HTTP **200 OK**;
* Validação da mensagem retornada pela API;
* Confirmação da autenticação correta do usuário;
* Verificação do recebimento do token de acesso (quando aplicável).

---

## Resultado

Os testes executados no Postman demonstraram o funcionamento correto do endpoint de login, validando a autenticação do usuário e o retorno esperado da API.

---

## Conclusão

O Postman foi utilizado com sucesso como ferramenta de teste manual para validar os serviços disponibilizados pela API do sistema **CUIDA+**, contribuindo para a verificação da confiabilidade e do correto funcionamento das funcionalidades implementadas.
