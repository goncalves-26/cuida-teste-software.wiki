 # CT-API-LOGIN-01 — Login válido

## Identificação

**Funcionalidade:** Login

**Tipo de teste:** API

**Endpoint:** POST /api/login

## Objetivo

Verificar se um usuário previamente cadastrado consegue realizar login no sistema utilizando credenciais válidas.

## Pré-condições

* API em execução.
* Usuário previamente cadastrado no sistema.

## Dados de Entrada

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}
```

## Técnica de Teste

Particionamento de Equivalência.

## Resultado Esperado

* Retornar sucesso na autenticação.
* Exibir a mensagem "Login realizado com sucesso".

## Resultado Obtido

* Login realizado com sucesso.

## Status

Aprovado.
