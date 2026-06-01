# CT-API-LOGIN-01 — Login válido

## Identificação

**ID:** CT-API-LOGIN-01

**Funcionalidade:** Login

**Tipo:** Teste de API

## Objetivo

Verificar se o sistema permite o login de um usuário previamente cadastrado.

## Pré-condições

* API em execução.
* Usuário previamente cadastrado.

## Dados de Entrada

Método:

```http
POST /api/login
```

Body:

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}
```

## Resultado Esperado

* Status HTTP 200.
* Mensagem: "Login realizado com sucesso".

## Técnica de Teste

Particionamento de Equivalência.

## Resultado Obtido

Teste executado com sucesso.
