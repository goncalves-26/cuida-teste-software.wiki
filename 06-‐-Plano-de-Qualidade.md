# 06 - Plano de Qualidade

O plano de qualidade do **CUIDA+** foi elaborado com base na norma **ISO/IEC 25010**, que define características de qualidade para produtos de software. O objetivo deste plano é estabelecer critérios mensuráveis para avaliar se o sistema atende às necessidades do projeto e se possui qualidade suficiente para ser utilizado no contexto acadêmico proposto.

## Objetivo do plano de qualidade

O objetivo deste plano é definir atributos de qualidade relevantes para o sistema, suas justificativas, metas quantitativas, métricas e formas de validação. Esses critérios serão utilizados para orientar a avaliação do produto e apoiar a modelagem dos testes.

## Atributos de qualidade selecionados

| Atributo | Justificativa | Meta ou critério mensurável | Métrica | Procedimento de validação |
|---|---|---|---|---|
| Usabilidade | O sistema deve ser simples para familiares que podem não possuir conhecimento técnico avançado. | Usuário deve concluir os fluxos principais com poucos passos e sem dificuldade excessiva. | Quantidade de etapas por fluxo e clareza das mensagens exibidas. | Revisão das telas e execução de testes de interface com Robot Framework/SeleniumLibrary. |
| Confiabilidade | O sistema deve evitar registros inválidos ou incompletos, principalmente em dados relacionados à saúde do idoso. | Campos obrigatórios devem ser validados em 100% dos formulários testados. | Percentual de validações corretas nos casos de teste. | Execução de testes positivos e negativos no Postman e na interface. |
| Segurança | O acesso às funcionalidades internas deve depender de autenticação. | Usuários sem login não devem acessar áreas internas do sistema. | Resultado dos testes de autenticação e tentativa de acesso não autorizado. | Testes de API e interface verificando login válido, inválido e acesso restrito. |
| Eficiência de desempenho | O sistema deve responder adequadamente em ambiente local durante os testes. | Respostas das principais requisições devem ocorrer em tempo aceitável durante a execução local. | Tempo de resposta observado nas requisições. | Verificação pelo Postman durante a execução dos testes de API. |
| Manutenibilidade | O projeto deve possuir organização que facilite entendimento, alteração e criação dos testes. | Requisitos, regras, histórias e testes devem possuir identificadores rastreáveis. | Quantidade de itens rastreados na matriz de rastreabilidade. | Revisão da matriz de rastreabilidade e relação entre requisitos e casos de teste. |

## Metodologia de validação

A validação da qualidade será realizada por meio da análise dos requisitos, execução de testes e verificação das evidências obtidas. Os testes planejados terão relação direta com os requisitos do sistema e serão documentados na Wiki do projeto.

A metodologia adotada contempla:

1. Identificação dos atributos de qualidade mais relevantes para o sistema.
2. Definição de metas mensuráveis para cada atributo.
3. Relacionamento dos atributos com requisitos e casos de teste.
4. Execução dos testes de API utilizando Postman.
5. Execução dos testes automatizados de interface utilizando Robot Framework e SeleniumLibrary.
6. Registro dos resultados e evidências na Wiki.
7. Análise dos resultados para verificar se os critérios definidos foram atendidos.

## Ferramentas previstas

| Ferramenta | Finalidade |
|---|---|
| GitHub Wiki | Documentação das entregas, requisitos, modelagem e evidências. |
| Postman | Execução e validação dos testes de API. |
| Robot Framework | Automação dos testes de interface. |
| SeleniumLibrary | Integração do Robot Framework com o navegador. |
| Navegador Chrome | Execução dos testes automatizados de interface. |
| VS Code | Organização dos arquivos do projeto e scripts de teste. |

## Relação com os testes

O plano de qualidade serve como referência para definir quais características serão avaliadas durante os testes. No caso do **CUIDA+**, os testes terão foco principalmente em usabilidade, confiabilidade, segurança e rastreabilidade.

As evidências obtidas nas execuções serão utilizadas para demonstrar se o sistema atende aos critérios definidos neste plano.