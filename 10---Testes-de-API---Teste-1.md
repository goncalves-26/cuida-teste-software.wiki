# Testes de API – Teste 1

## CT-API-LOGIN-01 — Login Válido

### Identificação

| Campo | Descrição |
|---------|---------|
| ID do Caso de Teste | CT-API-LOGIN-01 |
| Funcionalidade | Login |
| Tipo de Teste | API |
| Endpoint | `POST /api/login` |
| Técnica de Teste | Particionamento de Equivalência |

---

## Objetivo

Verificar se um usuário previamente cadastrado consegue realizar login no sistema utilizando credenciais válidas.

---

## Pré-condições

- API em execução;
- Banco de dados disponível;
- Usuário previamente cadastrado no sistema;
- Endpoint de autenticação acessível.

---

## Dados de Entrada

### Corpo da Requisição

```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}
```

---

## Procedimento de Teste

1. Abrir o Postman;
2. Selecionar o método `POST`;
3. Informar o endpoint `/api/login`;
4. Configurar o header `Content-Type: application/json`;
5. Inserir o corpo da requisição com as credenciais válidas;
6. Enviar a requisição;
7. Verificar a resposta retornada pela API.

---

## Resultado Esperado

- Retorno do status HTTP **200 OK**;
- Autenticação realizada com sucesso;
- Retorno da mensagem de confirmação de login;
- Geração do token de acesso, quando aplicável.

---

## Resultado Obtido

- Status HTTP **200 OK** retornado pela API;
- Usuário autenticado com sucesso;
- Mensagem de confirmação recebida conforme esperado.

---

## Evidência

A execução do teste foi realizada por meio do Postman, utilizando credenciais válidas de um usuário previamente cadastrado.

*(Inserir captura de tela da execução do teste aqui.)*

---

## Status

✅ **Aprovado**

---

## Conclusão

O teste validou corretamente o comportamento do endpoint de autenticação para credenciais válidas. O sistema realizou o login conforme esperado, atendendo aos critérios definidos para o caso de teste.