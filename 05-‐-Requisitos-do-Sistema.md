<html>
<body>
<!--StartFragment--><html><head></head><body><h1>05 - Requisitos do Sistema</h1><p>Os requisitos do sistema descrevem as funcionalidades e características que o <strong>CUIDA+</strong> deve possuir. Eles foram definidos com base nas regras de negócio e histórias de usuário, mantendo rastreabilidade entre a concepção do produto e os testes que serão realizados.</p><h2>Requisitos funcionais</h2>
Código | Requisito | Prioridade | Regras relacionadas | Histórias relacionadas
-- | -- | -- | -- | --
RF01 | O sistema deve permitir o cadastro de usuários com nome, e-mail e senha. | Alta | RN01, RN09 | HU01
RF02 | O sistema deve permitir a autenticação do usuário por meio de e-mail e senha. | Alta | RN02, RN09 | HU02
RF03 | O sistema deve permitir o cadastro de idosos vinculados ao usuário responsável. | Alta | RN03, RN04, RN09 | HU03
RF04 | O sistema deve permitir o registro de cuidados realizados para um idoso cadastrado. | Média | RN05, RN07, RN09 | HU04
RF05 | O sistema deve permitir o cadastro e consulta de medicamentos vinculados a um idoso. | Média | RN06, RN07, RN09 | HU05
RF06 | O sistema deve permitir a consulta dos registros de cuidados e informações cadastradas. | Média | RN07 | HU06
RF07 | O sistema deve disponibilizar uma área de gerenciamento para acompanhamento dos dados cadastrados. | Baixa | RN08 | HU07
RF08 | O sistema deve permitir a organização dos testes de forma rastreável, relacionando regras, histórias, requisitos e casos de teste. | Alta | RN10 | HU08

<h2>Critérios de aceitação em Gherkin</h2><h3>RF01 - Cadastro de usuário</h3><pre><code class="language-gherkin">Funcionalidade: Cadastro de usuário

Cenário: Cadastro realizado com dados válidos
Dado que o usuário acessa a tela de cadastro
Quando informa nome, e-mail e senha válidos
E confirma o cadastro
Então o sistema deve registrar o usuário
E exibir uma mensagem de cadastro realizado com sucesso
</code></pre><h3>RF02 - Autenticação de usuário</h3><pre><code class="language-gherkin">Funcionalidade: Login de usuário

Cenário: Login realizado com credenciais válidas
Dado que o usuário possui cadastro no sistema
Quando informa e-mail e senha corretos
E solicita acesso ao sistema
Então o sistema deve permitir o login
E direcionar o usuário para a área interna
</code></pre><h3>RF03 - Cadastro de idoso</h3><pre><code class="language-gherkin">Funcionalidade: Cadastro de idoso

Cenário: Cadastro de idoso com dados válidos
Dado que o usuário está autenticado no sistema
Quando informa nome, data de nascimento e responsável do idoso
E confirma o cadastro
Então o sistema deve registrar o idoso
E disponibilizar o idoso para consulta e registro de cuidados
</code></pre><h3>RF04 - Registro de cuidado</h3><pre><code class="language-gherkin">Funcionalidade: Registro de cuidado

Cenário: Registro de cuidado com dados válidos
Dado que existe um idoso cadastrado no sistema
Quando o usuário informa o tipo de cuidado, data, horário e observação
E salva o registro
Então o sistema deve armazenar o cuidado
E exibir o registro no histórico do idoso
</code></pre><h3>RF05 - Cadastro de medicamento</h3><pre><code class="language-gherkin">Funcionalidade: Cadastro de medicamento

Cenário: Cadastro de medicamento com dados válidos
Dado que existe um idoso cadastrado no sistema
Quando o usuário informa nome do medicamento, dosagem e horário
E salva o medicamento
Então o sistema deve armazenar o medicamento
E permitir sua consulta posteriormente
</code></pre><h3>RF06 - Consulta de registros</h3><pre><code class="language-gherkin">Funcionalidade: Consulta de registros

Cenário: Consulta de registros cadastrados
Dado que existem registros vinculados a um idoso
Quando o usuário acessa a área de consulta
Então o sistema deve exibir os registros disponíveis
E permitir a visualização das informações cadastradas
</code></pre><h3>RF07 - Área de gerenciamento</h3><pre><code class="language-gherkin">Funcionalidade: Área de gerenciamento

Cenário: Visualização dos dados pelo gerenciamento
Dado que existem informações cadastradas no sistema
Quando o usuário acessa a área de gerenciamento
Então o sistema deve exibir os dados cadastrados de forma organizada
</code></pre><h3>RF08 - Rastreabilidade dos testes</h3><pre><code class="language-gherkin">Funcionalidade: Rastreabilidade dos testes

Cenário: Relacionamento entre requisito e caso de teste
Dado que um caso de teste foi planejado
Quando ele for documentado na Wiki
Então deve apresentar relação com regra de negócio, história de usuário e requisito correspondente
</code></pre><h2>Observação</h2><p>Os requisitos foram definidos de forma objetiva para facilitar a validação do sistema. Essa organização permitirá que os próximos documentos, como FMEA, matriz de rastreabilidade, modelagem dos testes e evidências, sejam construídos com base em identificadores consistentes.</p></body></html><!--EndFragment-->
</body>
</html>