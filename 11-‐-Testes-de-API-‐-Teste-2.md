<html>
<body>
<!--StartFragment--><html><head></head><body><h1>11 - Testes de API - Teste 2</h1><h2>Cadastro de idoso via API</h2><p>Esta página documenta o segundo teste de API do projeto <strong>CUIDA+</strong>, referente ao cadastro de idoso. O objetivo é validar se o sistema permite o cadastro de idosos com idade igual ou superior ao limite mínimo definido e se rejeita corretamente dados inválidos, como idade abaixo do limite e nome ausente.</p><hr><h2>1. Identificação do teste</h2>
Item | Descrição
-- | --
Código do teste | CT-API-03
Funcionalidade | Cadastro de idoso
Tipo de teste | Teste de API
Ferramenta utilizada | Postman
Técnica utilizada | Análise de Valor de Borda
Requisito relacionado | RF03
História relacionada | HU03
Regras relacionadas | RN03, RN04
Falha FMEA relacionada | FM03

<p>Todos os casos executados retornaram o comportamento esperado, validando corretamente a regra de idade mínima para cadastro de idoso e a obrigatoriedade do campo nome.</p><hr><h2>7. Evidências da execução</h2><p>As evidências foram registradas por meio de prints da execução no Postman, mostrando o endpoint chamado, o status HTTP retornado, a resposta da API e o resultado dos testes automatizados no Postman.</p><h3>CT-API-03.1 - Idade abaixo do limite mínimo</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03-1-idade-abaixo-limite.png" alt="CT-API-03.1 - Idade abaixo do limite mínimo"></p><h3>CT-API-03.2 - Idade no limite permitido</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.2%20-%20Idade%20no%20limite%20permitido.png" alt="CT-API-03.2 - Idade no limite permitido"></p><h3>CT-API-03.3 - Idade acima do limite mínimo permitido</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.3%20-%20Idade%20acima%20do%20limite%20permitido.png" alt="CT-API-03.3 - Idade acima do limite mínimo permitido"></p><h3>CT-API-03.4 - Nome obrigatório</h3><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.4%20-%20Nome%20obrigat%C3%B3rio.png" alt="CT-API-03.4 - Nome obrigatório"></p><hr><h2>8. Conclusão</h2><p>O teste de API do cadastro de idoso foi executado com sucesso. A API rejeitou corretamente o cadastro com idade abaixo do limite mínimo e aceitou os cadastros com idade igual ou superior a 60 anos.</p><p>Além disso, o sistema também rejeitou corretamente o cadastro sem nome, demonstrando que a validação de campos obrigatórios está funcionando conforme esperado.</p><p>Dessa forma, o teste contribui para validar a confiabilidade da funcionalidade de cadastro de idoso e a aplicação correta das regras de negócio relacionadas à idade mínima e aos dados obrigatórios.</p></body></html><!--EndFragment-->
</body>
</html>