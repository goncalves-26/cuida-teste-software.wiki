<html>
<body>
<!--StartFragment--><html><head></head><body><h1>08 - Matriz de Rastreabilidade</h1><p>A matriz de rastreabilidade tem como objetivo relacionar regras de negócio, histórias de usuário, requisitos, riscos identificados na FMEA e casos de teste. Essa organização permite verificar se as funcionalidades principais do <strong>CUIDA+</strong> estão cobertas por testes e se cada teste possui ligação com uma necessidade real do projeto.</p><h2>Objetivo da rastreabilidade</h2><p>A rastreabilidade é importante para garantir que os testes não sejam criados de forma isolada. Cada caso de teste deve estar relacionado a uma regra de negócio, uma história de usuário e um requisito do sistema.</p><p>Dessa forma, é possível demonstrar que os testes planejados validam comportamentos importantes do sistema e contribuem para a qualidade do produto.</p><h2>Matriz principal</h2>
Regra de Negócio | História de Usuário | Requisito | Risco/Falha FMEA | Caso de Teste Planejado | Técnica de teste
-- | -- | -- | -- | -- | --
RN01, RN09 | HU01 | RF01 | FM01 | CT-API-01 / CT-UI-01 | Particionamento de Equivalência / Tabela de Decisão
RN02, RN09 | HU02 | RF02 | FM02 | CT-API-02 / CT-UI-02 | Particionamento de Equivalência
RN03, RN04, RN09 | HU03 | RF03 | FM03 | CT-API-03 / CT-UI-03 | Análise de Valor de Borda / Particionamento de Equivalência
RN05, RN07, RN09 | HU04 | RF04 | FM04 | CT-API-04 | Particionamento de Equivalência
RN06, RN07, RN09 | HU05 | RF05 | FM05 | CT-API-05 / CT-UI-04 | Tabela de Decisão
RN07 | HU06 | RF06 | FM06 | CT-API-06 | Teste de Ramificação
RN08 | HU07 | RF07 | FM07 | CT-UI-05 | Tabela de Decisão
RN10 | HU08 | RF08 | FM08 | CT-DOC-01 | Revisão documental

<h2>Observação sobre a execução</h2><p>Nesta etapa, a matriz apresenta os testes planejados. As evidências de execução serão registradas posteriormente, após a realização dos testes práticos no ambiente local.</p><p>Essa separação é importante para deixar claro que a rastreabilidade organiza o planejamento dos testes, enquanto as evidências comprovam os resultados obtidos após a execução.</p></body></html><!--EndFragment-->
</body>
</html>