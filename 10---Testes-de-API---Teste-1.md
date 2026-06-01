<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testes de API – Teste 1</h1><h2>CT-API-LOGIN-01 — Login Válido</h2><h3>Identificação</h3>
Campo | Descrição
-- | --
ID do Caso de Teste | CT-API-LOGIN-01
Funcionalidade | Login
Tipo de Teste | API
Endpoint | POST /api/login
Técnica de Teste | Particionamento de Equivalência

<hr><h2>Objetivo</h2><p>Verificar se um usuário previamente cadastrado consegue realizar login no sistema utilizando credenciais válidas.</p><hr><h2>Pré-condições</h2><ul><li><p>API em execução;</p></li><li><p>Banco de dados disponível;</p></li><li><p>Usuário previamente cadastrado no sistema;</p></li><li><p>Endpoint de autenticação acessível.</p></li></ul><hr><h2>Dados de Entrada</h2><h3>Corpo da Requisição</h3><pre><code class="language-json">{
  "email": "ana@email.com",
  "senha": "12345678"
}
</code></pre><hr><h2>Procedimento de Teste</h2><ol><li><p>Abrir o Postman;</p></li><li><p>Selecionar o método <code inline="">POST</code>;</p></li><li><p>Informar o endpoint <code inline="">/api/login</code>;</p></li><li><p>Configurar o header <code inline="">Content-Type: application/json</code>;</p></li><li><p>Inserir o corpo da requisição com as credenciais válidas;</p></li><li><p>Enviar a requisição;</p></li><li><p>Verificar a resposta retornada pela API.</p></li></ol><hr><h2>Resultado Esperado</h2><ul><li><p>Retorno do status HTTP <strong>200 OK</strong>;</p></li><li><p>Autenticação realizada com sucesso;</p></li><li><p>Retorno da mensagem de confirmação de login;</p></li><li><p>Geração do token de acesso, quando aplicável.</p></li></ul><hr><h2>Resultado Obtido</h2><ul><li><p>Status HTTP <strong>200 OK</strong> retornado pela API;</p></li><li><p>Usuário autenticado com sucesso;</p></li><li><p>Mensagem de confirmação recebida conforme esperado.</p></li></ul><hr><h2>Evidência</h2><p>A execução do teste foi realizada por meio do Postman, utilizando credenciais válidas de um usuário previamente cadastrado.</p><p><em>(Inserir captura de tela da execução do teste aqui.)</em></p><hr><h2>Status</h2><p>✅ <strong>Aprovado</strong></p><hr><h2>Conclusão</h2><p>O teste validou corretamente o comportamento do endpoint de autenticação para credenciais válidas. O sistema realizou o login conforme esperado, atendendo aos critérios definidos para o caso de teste.</p></body></html><!--EndFragment-->
</body>
</html>