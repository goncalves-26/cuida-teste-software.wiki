## Implementação dos Testes com Postman

### Ferramenta utilizada
Postman

---

### Objetivo
A ferramenta Postman foi utilizada para realizar testes manuais na API do sistema CUIDA+, validando endpoints, requisições e respostas.

---

### Processo de Implementação

- Criação de uma coleção no Postman chamada CUIDA+ API Tests  
- Organização dos endpoints da API  
- Configuração das requisições HTTP (GET, POST, etc.)  
- Definição de headers (Content-Type: application/json)  
- Envio de requisições com diferentes dados  
- Validação das respostas retornadas  

---

### Caso de Teste Implementado

#### Login de usuário (POST /api/login)

**Endpoint:** /api/login  
**Método:** POST  

**Corpo da requisição:**
```json
{
  "email": "ana@email.com",
  "senha": "12345678"
}

## Validações realizadas

- Status HTTP 200 OK  
- Mensagem de resposta da API  
- Autenticação correta do usuário  

---

## Resultado

Os testes executados no Postman validaram o funcionamento correto do endpoint de login.

---

## Conclusão

O Postman foi utilizado como ferramenta de teste manual para validação da API.