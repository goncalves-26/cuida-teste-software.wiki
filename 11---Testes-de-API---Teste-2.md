# Testes de API – Teste 2

## CT-API-LOGIN-02 — Usuário Não Encontrado

### Identificação

| Campo | Descrição |
|---------|---------|
| ID do Caso de Teste | CT-API-LOGIN-02 |
| Funcionalidade | Login |
| Tipo de Teste | API |
| Endpoint | `POST /api/login` |
| Técnica de Teste | Particionamento de Equivalência |

---

## Objetivo

Verificar se o sistema impede a autenticação quando o usuário informado não está cadastrado na base de dados.

---

## Pré-condições

- API em execução;
- Banco de dados disponível;
- Endpoint de autenticação acessível;
- Usuário informado não cadastrado no sistema.

---

## Dados de Entrada

### Corpo da Requisição

```json
{
  "email": "inexistente@email.com",
  "senha": "12345678"
}
```

---

## Procedimento de Teste

1. Abrir o Postman;
2. Selecionar o método `POST`;
3. Informar o endpoint `/api/login`;
4. Configurar o header `Content-Type: application/json`;
5. Inserir um e-mail não cadastrado no sistema;
6. Enviar a requisição;
7. Verificar a resposta retornada pela API.

---

## Resultado Esperado

- O login não deve ser realizado;
- O sistema deve impedir a autenticação do usuário;
- Retorno de mensagem informando que o usuário não foi encontrado;
- Retorno de código de erro compatível com a falha de autenticação.

---

## Resultado Obtido

- O login não foi realizado;
- O sistema bloqueou o acesso conforme esperado;
- Mensagem "Usuário não encontrado" retornada pela API.

---

## Evidência

A execução do teste foi realizada por meio do Postman utilizando um endereço de e-mail inexistente na base de dados.

*(Inserir captura de tela da execução do teste aqui.)*

---

## Status

✅ **Aprovado**

---

## Conclusão

O teste confirmou que o sistema trata corretamente tentativas de autenticação com usuários inexistentes, impedindo o acesso e retornando uma mensagem adequada ao problema identificado.