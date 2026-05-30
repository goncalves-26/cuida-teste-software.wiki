<html>
<body>
<!--StartFragment--><html><head></head><body><h1>10 - Testes de API - Teste 1</h1><h2>Cadastro de usuário via API</h2><p>Esta página documenta o primeiro teste de API do projeto <strong>CUIDA+</strong>, referente ao cadastro de usuário. O objetivo é validar se o sistema permite o cadastro de um familiar ou responsável com dados válidos e se rejeita corretamente dados inválidos, como nome ausente, e-mail inválido e senha inválida.</p><hr><h2>1. Identificação do teste</h2>
Item | Descrição
-- | --
Código do teste | CT-API-01
Funcionalidade | Cadastro de usuário
Tipo de teste | Teste de API
Ferramenta utilizada | Postman
Técnica utilizada | Particionamento de Equivalência
Requisito relacionado | RF01
História relacionada | HU01
Regras relacionadas | RN01, RN09
Falha FMEA relacionada | FM01

<p>Todos os casos executados retornaram o comportamento esperado, validando corretamente as entradas válidas e inválidas do cadastro de usuário.</p><hr><h2>7. Evidências da execução</h2><p>As evidências foram registradas por meio de prints da execução no Postman, mostrando o endpoint chamado, o status HTTP retornado, a resposta da API e o resultado dos testes automatizados no Postman.</p><h3>CT-API-01.1 - Cadastro com dados válidos</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-1-cadastro-dados-validos.png" alt="CT-API-01.1 - Cadastro com dados válidos"></p><h3>CT-API-01.2 - Nome obrigatório</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-2-nome-obrigatorio.png" alt="CT-API-01.2 - Nome obrigatório"></p><h3>CT-API-01.3 - E-mail inválido</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-3-email-invalido.png" alt="CT-API-01.3 - E-mail inválido"></p><h3>CT-API-01.4 - Senha inválida</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-4-senha-invalida.png" alt="CT-API-01.4 - Senha inválida"></p><hr><h2>8. Conclusão</h2><p>O teste de API do cadastro de usuário foi executado com sucesso. A API aceitou corretamente os dados válidos e rejeitou os dados inválidos conforme as regras definidas para o sistema.</p><p>Dessa forma, o teste contribui para validar a confiabilidade da funcionalidade de cadastro, garantindo que apenas informações adequadas sejam aceitas pelo sistema.</p></body></html><!--EndFragment-->
</body>
</html>