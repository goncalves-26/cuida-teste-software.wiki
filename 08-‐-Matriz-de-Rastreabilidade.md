# 08 - Matriz de Rastreabilidade

## Monitoramento: Rastreabilidade

Esta página apresenta a matriz de rastreabilidade do projeto **CUIDA+**, relacionando requisitos, histórias de usuário, regras de negócio, modos de falha e casos de teste.

A rastreabilidade permite verificar se os requisitos definidos para o sistema possuem cobertura por testes e se os modos de falha identificados na FMEA possuem testes de controle associados.

---

## 1. Objetivo da rastreabilidade

O objetivo da matriz de rastreabilidade é garantir que cada requisito importante do sistema esteja relacionado a casos de teste capazes de validar o comportamento esperado e controlar falhas potenciais.

A matriz também permite acompanhar a relação entre:

* requisitos funcionais;
* histórias de usuário;
* regras de negócio;
* modos de falha;
* testes de aceite;
* testes de controle de falha.

---

## 2. Legenda dos estados

| Estado | Significado   |
| ------ | ------------- |
| P      | Pendente      |
| C      | Em construção |
| I      | Implementado  |
| A      | Aprovado      |
| R      | Reprovado     |
| -      | Não se aplica |

---

## 3. Requisitos rastreados

| ID   | Requisito                                                                    |
| ---- | ---------------------------------------------------------------------------- |
| RF01 | O sistema deve permitir o cadastro de usuário/familiar responsável.          |
| RF03 | O sistema deve permitir o cadastro de idosos vinculados ao cuidado familiar. |

---

## 4. Histórias de usuário relacionadas

| ID   | História de usuário                                                                                    |
| ---- | ------------------------------------------------------------------------------------------------------ |
| HU01 | Como familiar responsável, quero me cadastrar no sistema para acompanhar a rotina de cuidado do idoso. |
| HU03 | Como familiar responsável, quero cadastrar um idoso para organizar suas informações de acompanhamento. |

---

## 5. Regras de negócio relacionadas

| ID   | Regra de negócio                                                          |
| ---- | ------------------------------------------------------------------------- |
| RN01 | O cadastro de usuário deve exigir nome, e-mail e senha válidos.           |
| RN03 | O cadastro de idoso deve exigir nome e idade válidos.                     |
| RN04 | O sistema deve considerar idade mínima de 60 anos para cadastro de idoso. |
| RN09 | O sistema deve validar campos obrigatórios antes de concluir o cadastro.  |

---

## 6. Modos de falha relacionados

| ID   | Modo de falha                                                       |
| ---- | ------------------------------------------------------------------- |
| FM01 | Sistema permite cadastrar usuário sem nome.                         |
| FM02 | Sistema permite cadastrar usuário com e-mail inválido.              |
| FM03 | Sistema permite cadastrar idoso sem nome.                           |
| FM04 | Sistema permite cadastrar pessoa com idade abaixo do limite mínimo. |
| FM05 | Sistema permite senha inválida ou confirmação diferente.            |

---

## 7. Testes de aceite

Os testes de aceite verificam se o sistema atende aos comportamentos esperados pelos usuários.

| ID  | Caso de teste                                         | Requisito | História | Regra de negócio | Resultado esperado                         | Estado |
| --- | ----------------------------------------------------- | --------- | -------- | ---------------- | ------------------------------------------ | ------ |
| T01 | Cadastro de usuário com dados válidos                 | RF01      | HU01     | RN01, RN09       | Usuário cadastrado com sucesso             | A      |
| T02 | Cadastro de usuário pela interface com dados válidos  | RF01      | HU01     | RN01, RN09       | Mensagem de cadastro realizado com sucesso | A      |
| T03 | Cadastro de idoso com idade no limite permitido       | RF03      | HU03     | RN03, RN04, RN09 | Idoso cadastrado com sucesso               | A      |
| T04 | Cadastro de idoso com idade acima do limite permitido | RF03      | HU03     | RN03, RN04, RN09 | Idoso cadastrado com sucesso               | A      |
| T05 | Cadastro de idoso pela interface com dados válidos    | RF03      | HU03     | RN03, RN04, RN09 | Mensagem de idoso cadastrado com sucesso   | A      |

---

## 8. Testes de controle de falha

Os testes de controle de falha verificam se o sistema impede comportamentos incorretos relacionados aos modos de falha identificados na FMEA.

| ID   | Caso de teste                                       | Modo de falha controlado | Requisito | Regra de negócio | Resultado esperado                    | Estado |
| ---- | --------------------------------------------------- | ------------------------ | --------- | ---------------- | ------------------------------------- | ------ |
| TF01 | Cadastro de usuário sem nome                        | FM01                     | RF01      | RN01, RN09       | Sistema exibe “Nome obrigatório”      | A      |
| TF02 | Cadastro de usuário com e-mail inválido             | FM02                     | RF01      | RN01, RN09       | Sistema exibe “E-mail inválido”       | A      |
| TF03 | Cadastro de usuário com senha inválida              | FM05                     | RF01      | RN01, RN09       | Sistema exibe “Senha inválida”        | A      |
| TF04 | Cadastro de idoso com idade abaixo do limite mínimo | FM04                     | RF03      | RN03, RN04, RN09 | Sistema exibe “Idade mínima inválida” | A      |
| TF05 | Cadastro de idoso sem nome                          | FM03                     | RF03      | RN03, RN09       | Sistema exibe “Nome obrigatório”      | A      |

---

## 9. Matriz de rastreabilidade dos testes

| Teste | Tipo              | RF01 | RF03 | FM01 | FM02 | FM03 | FM04 | FM05 |
| ----- | ----------------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| T01   | Aceite            | A    | -    | -    | -    | -    | -    | -    |
| T02   | Aceite            | A    | -    | -    | -    | -    | -    | -    |
| T03   | Aceite            | -    | A    | -    | -    | -    | -    | -    |
| T04   | Aceite            | -    | A    | -    | -    | -    | -    | -    |
| T05   | Aceite            | -    | A    | -    | -    | -    | -    | -    |
| TF01  | Controle de falha | A    | -    | A    | -    | -    | -    | -    |
| TF02  | Controle de falha | A    | -    | -    | A    | -    | -    | -    |
| TF03  | Controle de falha | A    | -    | -    | -    | -    | -    | A    |
| TF04  | Controle de falha | -    | A    | -    | -    | -    | A    | -    |
| TF05  | Controle de falha | -    | A    | -    | -    | A    | -    | -    |

---

## 10. Relação geral entre requisitos, regras, falhas e testes

| Requisito | História | Regras de negócio | Modos de falha   | Testes relacionados        |
| --------- | -------- | ----------------- | ---------------- | -------------------------- |
| RF01      | HU01     | RN01, RN09        | FM01, FM02, FM05 | T01, T02, TF01, TF02, TF03 |
| RF03      | HU03     | RN03, RN04, RN09  | FM03, FM04       | T03, T04, T05, TF04, TF05  |

---

## 11. Conclusão

A matriz de rastreabilidade demonstra que os requisitos principais do sistema **CUIDA+** possuem cobertura por testes de aceite e testes de controle de falha.

Também é possível observar que os modos de falha identificados na FMEA estão relacionados a casos de teste específicos, garantindo maior consistência entre requisitos, regras de negócio, riscos e validação do sistema.
