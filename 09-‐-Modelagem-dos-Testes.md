<html>
<body>
<!--StartFragment--><html><head></head><body><h1>09 - Modelagem dos Testes</h1><p>A modelagem dos testes do <strong>CUIDA+</strong> foi elaborada com base nas técnicas abordadas na disciplina de <strong>Teste de Software</strong>. O objetivo é definir cenários de teste coerentes com as regras de negócio, histórias de usuário, requisitos do sistema e riscos identificados na FMEA.</p><h2>Objetivo da modelagem</h2><p>A modelagem tem como finalidade transformar os requisitos do sistema em casos de teste organizados. Dessa forma, cada teste passa a ter uma justificativa clara, um comportamento esperado e uma relação direta com a documentação do projeto.</p><p>As técnicas utilizadas neste projeto são:</p><ul><li><p>Particionamento de Equivalência;</p></li><li><p>Análise de Valor de Borda;</p></li><li><p>Tabela de Decisão;</p></li><li><p>Teste de Ramificação, quando aplicável.</p></li></ul><h2>Técnica 1: Particionamento de Equivalência</h2><p>O Particionamento de Equivalência divide os dados de entrada em grupos válidos e inválidos. A ideia é que valores dentro da mesma classe tenham comportamento semelhante no sistema.</p><h3>Aplicação no CUIDA+</h3><p>Funcionalidade: <strong>Cadastro de usuário</strong></p><p>Requisito relacionado: <strong>RF01</strong><br>História relacionada: <strong>HU01</strong><br>Regras relacionadas: <strong>RN01, RN09</strong><br>Falha relacionada: <strong>FM01</strong></p>
Classe | Entrada | Resultado esperado
-- | -- | --
Válida | Nome preenchido, e-mail válido e senha válida | Usuário cadastrado com sucesso.
Inválida | Nome vazio | Sistema deve rejeitar o cadastro.
Inválida | E-mail em formato inválido | Sistema deve rejeitar o cadastro.
Inválida | Senha vazia ou fraca | Sistema deve rejeitar o cadastro.

<h2>Relação com a etapa prática</h2><p>A modelagem apresentada nesta página será utilizada como base para a criação dos testes práticos no Postman e no Robot Framework com SeleniumLibrary.</p><p>Na etapa de execução, serão selecionados testes de API e testes de interface compatíveis com a contribuição individual exigida na atividade N2 AT1.</p></body></html><!--EndFragment-->
</body>
</html>