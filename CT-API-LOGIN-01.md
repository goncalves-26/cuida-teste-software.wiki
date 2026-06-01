# CT-API-LOGIN-01 — Login válido

## Endpoint
POST /api/login

---

## Descrição
Este endpoint realiza a autenticação de um usuário no sistema.

---

## Objetivo do Teste
Verificar se um usuário previamente cadastrado consegue realizar login com credenciais válidas.

---

## Requisição

### URL
/api/login

### Método
POST

### Headers
Content-Type: application/json

---

## Corpo da Requisição (Request Body)

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}