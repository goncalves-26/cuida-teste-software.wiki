# CT-API-LOGIN-02 — Usuário não encontrado

## Identificação

**Funcionalidade:** Login

**Tipo de teste:** API

**Endpoint:** POST /api/login

## Objetivo

Verificar se o sistema impede o acesso quando um usuário não está cadastrado.

## Pré-condições

* API em execução.

## Dados de Entrada

```json
{
  "email": "inexistente@email.com",
  "senha": "12345678"
}
```

## Técnica de Teste

Particionamento de Equivalência.

## Resultado Esperado

* O login não deve ser realizado.
* Exibir a mensagem "Usuário não encontrado".

## Resultado Obtido

* Usuário não encontrado.

## Status

Aprovado.
