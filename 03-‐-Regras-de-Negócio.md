<html>
<body>
<!--StartFragment--><html><head></head><body><h1>03 - Regras de Negócio</h1><p>As regras de negócio do <strong>CUIDA+</strong> definem condições e restrições que orientam o funcionamento do sistema. Elas servem como base para a criação dos requisitos, critérios de aceitação, modelagem dos testes e validação das funcionalidades.</p><h2>Regras de negócio</h2>
Código | Regra de Negócio | Descrição
-- | -- | --
RN01 | Cadastro obrigatório de usuário | Para utilizar o sistema, o familiar ou responsável deve possuir cadastro com informações básicas válidas.
RN02 | Autenticação obrigatória | O acesso às funcionalidades internas do sistema deve ocorrer somente após login com e-mail e senha cadastrados.
RN03 | Cadastro obrigatório do idoso | Para registrar cuidados, medicamentos ou consultas, deve existir pelo menos um idoso cadastrado no sistema.
RN04 | Dados mínimos do idoso | O cadastro do idoso deve conter informações mínimas, como nome, data de nascimento e responsável vinculado.
RN05 | Registro de cuidado vinculado ao idoso | Todo registro de cuidado deve estar associado a um idoso previamente cadastrado.
RN06 | Controle de medicamentos | O sistema deve permitir o cadastro de medicamentos com nome, dosagem, horário e observações.
RN07 | Consulta de informações cadastradas | O usuário autenticado deve conseguir consultar os idosos, medicamentos e registros de cuidado vinculados ao seu cadastro.
RN08 | Área de gerenciamento | O sistema deve possuir uma área de gerenciamento para visualizar e acompanhar os dados cadastrados.
RN09 | Validação de campos obrigatórios | O sistema deve impedir o envio de formulários quando campos obrigatórios estiverem vazios ou inválidos.
RN10 | Rastreabilidade dos testes | Cada funcionalidade testada deve estar relacionada a uma regra de negócio, história de usuário e requisito do sistema.

<h2>Importância das regras de negócio</h2><p>As regras de negócio ajudam a garantir que o sistema seja testado com base em comportamentos esperados e condições reais de uso. Dessa forma, elas contribuem para que os testes sejam planejados de maneira mais objetiva, evitando validações genéricas ou desconectadas da proposta do produto.</p><p>No contexto do projeto, essas regras também serão utilizadas como base para a matriz de rastreabilidade, a análise FMEA e a modelagem dos testes de API e interface.</p></body></html><!--EndFragment-->
</body>
</html>