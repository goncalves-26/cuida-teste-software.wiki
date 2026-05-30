<html>
<body>
<!--StartFragment--><html><head></head><body><h1>13 - Testes de Interface - Teste 2</h1><h2>Cadastro de idoso pela interface</h2><p>Esta página documenta o segundo teste automatizado de interface do projeto <strong>CUIDA+</strong>, referente à tela de cadastro de idoso. O objetivo é validar se a interface permite o cadastro de um idoso com idade válida e se impede o envio de informações inválidas ou incompletas.</p><hr><h2>1. Identificação do teste</h2>
Item | Descrição
-- | --
Código do teste | CT-UI-03
Funcionalidade | Cadastro de idoso pela interface
Tipo de teste | Teste automatizado de interface
Ferramenta utilizada | Robot Framework
Biblioteca utilizada | SeleniumLibrary
Técnica utilizada | Análise de Valor de Borda
Requisito relacionado | RF03
História relacionada | HU03
Regras relacionadas | RN03, RN04, RN09
Falha FMEA relacionada | FM03

<hr><h2>8. Evidência da execução</h2><p>A evidência abaixo mostra a execução dos testes automatizados com Robot Framework, indicando que os casos do cadastro de idoso foram executados com sucesso.</p><p><img src="https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-UI-01-e-CT-UI-03-resultado-robot-framework.png" alt="Resultado dos testes automatizados de interface"></p><hr><h2>9. Conclusão</h2><p>O teste automatizado de interface do cadastro de idoso foi executado com sucesso. A tela rejeitou corretamente o cadastro com idade abaixo do limite mínimo, aceitou cadastros com idade igual ou superior a 60 anos e exibiu mensagem adequada quando o campo nome não foi preenchido.</p><p>Com isso, o teste contribui para validar a funcionalidade da interface de cadastro de idoso, garantindo que as principais regras de negócio sejam refletidas corretamente para o usuário final.</p></body></html><!--EndFragment-->
</body>
</html>