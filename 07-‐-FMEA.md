# 07 - FMEA

## Análise e Controle de Risco de Produto

A análise FMEA, do inglês **Failure Mode and Effects Analysis**, é uma técnica utilizada para identificar possíveis modos de falha em um sistema, avaliar seus efeitos, estimar riscos e definir ações de controle.

No projeto **CUIDA+**, a FMEA foi aplicada para analisar falhas que poderiam comprometer o uso do sistema no contexto do cuidado familiar compartilhado da saúde de idosos.

---

## 1. Objetivo da FMEA

O objetivo da FMEA neste projeto é identificar falhas potenciais relacionadas às principais funcionalidades do sistema, especialmente:

* cadastro de usuário;
* validação de dados obrigatórios;
* cadastro de idoso;
* validação de idade mínima;
* segurança e consistência no cadastro.

A análise contribui para a prevenção de problemas, melhora da qualidade do sistema e definição de testes mais direcionados.

---

## 2. Critérios utilizados

Para calcular o risco de cada falha, foram utilizados três critérios:

| Critério       | Descrição                                                                  |
| -------------- | -------------------------------------------------------------------------- |
| Severidade (S) | Mede o impacto da falha para o usuário ou para o funcionamento do sistema. |
| Ocorrência (O) | Mede a probabilidade de a falha acontecer.                                 |
| Detecção (D)   | Mede a dificuldade de identificar a falha antes que ela afete o usuário.   |

O índice de risco foi calculado da seguinte forma:

**RPN = Severidade x Ocorrência x Detecção**

Quanto maior o RPN, maior a prioridade de controle da falha.

---

## 3. Tabela FMEA

| ID   | Função do sistema   | Modo de falha                                           | Efeito da falha                               | Causa provável                          |  S |  O |  D | RPN | Ação de controle                                 |
| ---- | ------------------- | ------------------------------------------------------- | --------------------------------------------- | --------------------------------------- | -: | -: | -: | --: | ------------------------------------------------ |
| FM01 | Cadastro de usuário | Sistema permite cadastrar usuário sem nome              | Usuário incompleto é registrado               | Falha na validação de campo obrigatório |  7 |  4 |  3 |  84 | Testar rejeição de cadastro sem nome             |
| FM02 | Cadastro de usuário | Sistema permite cadastrar usuário com e-mail inválido   | Contato incorreto é registrado                | Falha na validação do formato de e-mail |  6 |  5 |  3 |  90 | Testar rejeição de e-mail inválido               |
| FM03 | Cadastro de idoso   | Sistema permite cadastrar idoso sem nome                | Registro do idoso fica incompleto             | Falha na validação de campo obrigatório |  8 |  4 |  3 |  96 | Testar rejeição de idoso sem nome                |
| FM04 | Cadastro de idoso   | Sistema permite idade abaixo do limite mínimo           | Pessoa fora do critério de idoso é cadastrada | Falha na regra de idade mínima          |  8 |  5 |  4 | 160 | Testar idade abaixo, no limite e acima do limite |
| FM05 | Cadastro de usuário | Sistema permite senha inválida ou confirmação diferente | Cadastro inseguro ou inconsistente            | Falha na validação de senha             |  7 |  5 |  4 | 140 | Testar senha inválida e senhas diferentes        |

---

## 4. Matriz FMEA por prioridade de risco

| ID   | Modo de falha resumido                       | RPN | Prioridade |
| ---- | -------------------------------------------- | --: | ---------- |
| FM04 | Cadastro de idoso com idade abaixo do limite | 160 | Alta       |
| FM05 | Senha inválida ou confirmação diferente      | 140 | Alta       |
| FM03 | Cadastro de idoso sem nome                   |  96 | Média      |
| FM02 | Cadastro de usuário com e-mail inválido      |  90 | Média      |
| FM01 | Cadastro de usuário sem nome                 |  84 | Média      |

---

## 5. Falha selecionada para destaque

A falha selecionada para destaque foi a **FM04 - Sistema permite cadastrar pessoa com idade abaixo do limite mínimo**.

Essa falha possui RPN 160 e foi classificada como prioridade alta, pois o sistema **CUIDA+** tem como foco o cuidado de idosos. Portanto, permitir cadastro com idade abaixo de 60 anos compromete uma regra central do projeto.

---

## 6. Ações de controle

| ID da ação | Modo de falha relacionado | Ação de controle                               | Tipo de teste              |
| ---------- | ------------------------- | ---------------------------------------------- | -------------------------- |
| AC01       | FM01                      | Validar que o sistema rejeita usuário sem nome | Teste de controle de falha |
| AC02       | FM02                      | Validar que o sistema rejeita e-mail inválido  | Teste de controle de falha |
| AC03       | FM03                      | Validar que o sistema rejeita idoso sem nome   | Teste de controle de falha |
| AC04       | FM04                      | Validar idade 59, 60 e 61 anos                 | Análise de Valor de Borda  |
| AC05       | FM05                      | Validar senha inválida e confirmação diferente | Tabela de Decisão          |

---

## 7. Relação entre FMEA e testes

| Modo de falha | Caso de teste relacionado | Resultado esperado                                          |
| ------------- | ------------------------- | ----------------------------------------------------------- |
| FM01          | CT-API-01.2 / CT-UI-01.2  | Sistema deve exibir “Nome obrigatório”                      |
| FM02          | CT-API-01.3 / CT-UI-01.3  | Sistema deve exibir “E-mail inválido”                       |
| FM03          | CT-API-03.4 / CT-UI-03.4  | Sistema deve exibir “Nome obrigatório”                      |
| FM04          | CT-API-03.1 / CT-UI-03.1  | Sistema deve exibir “Idade mínima inválida”                 |
| FM05          | CT-UI-01.4 / CT-UI-01.5   | Sistema deve exibir “Senha inválida” ou “Senhas diferentes” |

---

## 8. Conclusão da FMEA

A análise FMEA permitiu identificar cinco modos de falha relevantes para o projeto **CUIDA+**, relacionados principalmente ao cadastro de usuários e idosos.

Os maiores riscos identificados estão associados ao cadastro de idosos com idade abaixo do limite mínimo e à validação de senha, pois esses pontos afetam diretamente regras importantes do sistema.

As ações de controle propostas foram relacionadas a testes de API e testes automatizados de interface, garantindo rastreabilidade entre riscos, requisitos, regras de negócio e casos de teste.
