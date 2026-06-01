# Evidências e Relatórios

## Relatório de Execução – CT-API-LOGIN-01

### Data da Execução
01/06/2026

### Ferramenta Utilizada
Postman

### Resultado Esperado
Retornar sucesso na autenticação do usuário.

### Resultado Obtido
Login realizado com sucesso.

### Status
✅ Aprovado

### Evidência

<img width="1298" height="802" alt="CT-API-LOGIN-03" src="https://github.com/user-attachments/assets/350f1aee-12a0-488f-9bee-cf75f1ff45c5" />

---

## Relatório de Execução – CT-API-LOGIN-02

### Data da Execução
01/06/2026

### Ferramenta Utilizada
Postman

### Resultado Esperado
Impedir o login de usuário inexistente.

### Resultado Obtido
O sistema retornou a mensagem "Usuário não encontrado".

### Status
✅ Aprovado

### Evidência

<img width="1297" height="799" alt="CT-API-LOGIN-04" src="https://github.com/user-attachments/assets/f11bba2f-7233-4bbb-be0c-c13833c0c293" />

## Endpoint Testado

### Login de Usuário

**Endpoint:** `/api/login`

**Método:** `POST`

**Objetivo:**  
Permitir que um usuário previamente cadastrado realize autenticação no sistema.

### Requisição

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}
```

### Resposta Esperada

```json
{
  "message": "Login realizado com sucesso"
}
```

**Status HTTP Esperado:** `200 OK`

### Técnica de Teste

Particionamento de Equivalência.

### Casos de Teste Aplicados

| ID | Cenário |
|----|----------|
| CT-API-LOGIN-01 | Login válido |
| CT-API-LOGIN-02 | Usuário não encontrado |

### Resultado

O endpoint respondeu conforme o esperado nos cenários executados.

## Modelagem do Endpoint POST /api/login

### Classes de Equivalência

| Classe | Tipo |
|----------|----------|
| Usuário cadastrado + senha correta | Válida |
| Usuário inexistente | Inválida |
| Senha incorreta | Inválida |
| Campos vazios | Inválida |

### Casos de Teste Gerados

| ID | Classe Testada |
|------|------|
| CT-API-LOGIN-01 | Válida |
| CT-API-LOGIN-02 | Usuário inexistente |