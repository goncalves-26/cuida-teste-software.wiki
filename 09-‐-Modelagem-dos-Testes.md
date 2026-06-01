# 09 - Modelagem dos Testes

A modelagem dos testes do **CUIDA+** foi elaborada com base nas técnicas abordadas na disciplina de **Teste de Software**. O objetivo é definir cenários de teste coerentes com as regras de negócio, histórias de usuário, requisitos do sistema e riscos identificados na FMEA.

---

## 1. Objetivo da modelagem

A modelagem tem como finalidade transformar os requisitos do sistema em casos de teste organizados. Dessa forma, cada teste passa a ter uma justificativa clara, um comportamento esperado e uma relação direta com a documentação do projeto.

As técnicas utilizadas são:

* Particionamento de Equivalência;
* Análise de Valor de Borda;
* Tabela de Decisão.

---

# 2. Particionamento de Equivalência

O Particionamento de Equivalência divide os dados de entrada em classes válidas e inválidas. A ideia é que valores pertencentes à mesma classe apresentem comportamento semelhante no sistema.

---

## PE01 - Cadastro de usuário

| Item                  | Descrição           |
| --------------------- | ------------------- |
| Código                | PE01                |
| Funcionalidade        | Cadastro de usuário |
| Requisito relacionado | RF01                |
| História relacionada  | HU01                |
| Regras relacionadas   | RN01, RN09          |
| Falhas relacionadas   | FM01, FM02, FM05    |

### Classes de equivalência

| Classe   | Entrada                                       | Resultado esperado                     |
| -------- | --------------------------------------------- | -------------------------------------- |
| Válida   | Nome preenchido, e-mail válido e senha válida | Usuário cadastrado com sucesso         |
| Inválida | Nome vazio                                    | Sistema deve exibir “Nome obrigatório” |
| Inválida | E-mail em formato inválido                    | Sistema deve exibir “E-mail inválido”  |
| Inválida | Senha inválida                                | Sistema deve exibir “Senha inválida”   |

### Casos de teste derivados

| Caso       | Dados de entrada                                                                  | Resultado esperado             |
| ---------- | --------------------------------------------------------------------------------- | ------------------------------ |
| CT-PE01-01 | Nome: Ana Paula / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 12345678 | Cadastro realizado com sucesso |
| CT-PE01-02 | Nome vazio / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 12345678      | Nome obrigatório               |
| CT-PE01-03 | Nome: Ana Paula / E-mail: anaemail.com / Senha: 12345678                          | E-mail inválido                |
| CT-PE01-04 | Nome: Ana Paula / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 123      | Senha inválida                 |

---

## PE02 - Cadastro de idoso

| Item                  | Descrição         |
| --------------------- | ----------------- |
| Código                | PE02              |
| Funcionalidade        | Cadastro de idoso |
| Requisito relacionado | RF03              |
| História relacionada  | HU03              |
| Regras relacionadas   | RN03, RN04, RN09  |
| Falhas relacionadas   | FM03, FM04        |

### Classes de equivalência

| Classe   | Entrada                                             | Resultado esperado                          |
| -------- | --------------------------------------------------- | ------------------------------------------- |
| Válida   | Nome preenchido e idade igual ou superior a 60 anos | Idoso cadastrado com sucesso                |
| Inválida | Nome vazio                                          | Sistema deve exibir “Nome obrigatório”      |
| Inválida | Idade abaixo de 60 anos                             | Sistema deve exibir “Idade mínima inválida” |

### Casos de teste derivados

| Caso       | Dados de entrada               | Resultado esperado           |
| ---------- | ------------------------------ | ---------------------------- |
| CT-PE02-01 | Nome: José Carlos / Idade: 60  | Idoso cadastrado com sucesso |
| CT-PE02-02 | Nome: Maria Helena / Idade: 61 | Idoso cadastrado com sucesso |
| CT-PE02-03 | Nome vazio / Idade: 60         | Nome obrigatório             |
| CT-PE02-04 | Nome: José Carlos / Idade: 59  | Idade mínima inválida        |

---

# 3. Análise de Valor de Borda

A Análise de Valor de Borda verifica valores próximos aos limites aceitos pelo sistema. Essa técnica é útil porque muitos erros ocorrem justamente nas extremidades dos intervalos permitidos.

---

## BVA01 - Idade mínima para cadastro de idoso

| Item                  | Descrição               |
| --------------------- | ----------------------- |
| Código                | BVA01                   |
| Funcionalidade        | Cadastro de idoso       |
| Requisito relacionado | RF03                    |
| História relacionada  | HU03                    |
| Regras relacionadas   | RN03, RN04, RN09        |
| Falha relacionada     | FM04                    |
| Limite analisado      | Idade mínima de 60 anos |

### Valores de borda

| Valor | Situação                  | Resultado esperado           |
| ----: | ------------------------- | ---------------------------- |
|    59 | Abaixo do limite          | Idade mínima inválida        |
|    60 | No limite permitido       | Idoso cadastrado com sucesso |
|    61 | Acima do limite permitido | Idoso cadastrado com sucesso |

### Casos de teste derivados

| Caso        | Dados de entrada               | Resultado esperado           |
| ----------- | ------------------------------ | ---------------------------- |
| CT-BVA01-01 | Nome: José Carlos / Idade: 59  | Idade mínima inválida        |
| CT-BVA01-02 | Nome: José Carlos / Idade: 60  | Idoso cadastrado com sucesso |
| CT-BVA01-03 | Nome: Maria Helena / Idade: 61 | Idoso cadastrado com sucesso |

---

## BVA02 - Tamanho mínimo da senha

| Item                  | Descrição                        |
| --------------------- | -------------------------------- |
| Código                | BVA02                            |
| Funcionalidade        | Cadastro de usuário              |
| Requisito relacionado | RF01                             |
| História relacionada  | HU01                             |
| Regras relacionadas   | RN01, RN09                       |
| Falha relacionada     | FM05                             |
| Limite analisado      | Senha com no mínimo 8 caracteres |

### Valores de borda

|        Valor | Situação                  | Resultado esperado             |
| -----------: | ------------------------- | ------------------------------ |
| 7 caracteres | Abaixo do limite          | Senha inválida                 |
| 8 caracteres | No limite permitido       | Cadastro realizado com sucesso |
| 9 caracteres | Acima do limite permitido | Cadastro realizado com sucesso |

### Casos de teste derivados

| Caso        | Dados de entrada                                                                   | Resultado esperado             |
| ----------- | ---------------------------------------------------------------------------------- | ------------------------------ |
| CT-BVA02-01 | Nome: Ana Paula / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 1234567   | Senha inválida                 |
| CT-BVA02-02 | Nome: Ana Paula / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 12345678  | Cadastro realizado com sucesso |
| CT-BVA02-03 | Nome: Ana Paula / E-mail: [ana@email.com](mailto:ana@email.com) / Senha: 123456789 | Cadastro realizado com sucesso |

---

# 4. Tabela de Decisão

A Tabela de Decisão é utilizada quando o comportamento esperado do sistema depende da combinação de várias condições. No CUIDA+, essa técnica é aplicada principalmente na validação dos campos de cadastro.

---

## TD01 - Validação do cadastro de usuário

| Item                  | Descrição           |
| --------------------- | ------------------- |
| Código                | TD01                |
| Funcionalidade        | Cadastro de usuário |
| Requisito relacionado | RF01                |
| História relacionada  | HU01                |
| Regras relacionadas   | RN01, RN09          |
| Falhas relacionadas   | FM01, FM02, FM05    |

### Condições e regras

| Condição / Regra                 | CT-TD01-01         | CT-TD01-02       | CT-TD01-03      | CT-TD01-04     | CT-TD01-05        |
| -------------------------------- | ------------------ | ---------------- | --------------- | -------------- | ----------------- |
| Nome preenchido                  | Sim                | Não              | Sim             | Sim            | Sim               |
| E-mail válido                    | Sim                | Sim              | Não             | Sim            | Sim               |
| Senha com no mínimo 8 caracteres | Sim                | Sim              | Sim             | Não            | Sim               |
| Confirmação igual à senha        | Sim                | Sim              | Sim             | Sim            | Não               |
| Resultado esperado               | Cadastro realizado | Nome obrigatório | E-mail inválido | Senha inválida | Senhas diferentes |

### Casos de teste derivados

| Caso       | Dados de entrada                                                     | Resultado esperado             |
| ---------- | -------------------------------------------------------------------- | ------------------------------ |
| CT-TD01-01 | Nome preenchido, e-mail válido, senha válida e confirmação igual     | Cadastro realizado com sucesso |
| CT-TD01-02 | Nome vazio, e-mail válido, senha válida e confirmação igual          | Nome obrigatório               |
| CT-TD01-03 | Nome preenchido, e-mail inválido, senha válida e confirmação igual   | E-mail inválido                |
| CT-TD01-04 | Nome preenchido, e-mail válido, senha inválida e confirmação igual   | Senha inválida                 |
| CT-TD01-05 | Nome preenchido, e-mail válido, senha válida e confirmação diferente | Senhas diferentes              |

---

## TD02 - Validação do cadastro de idoso

| Item                  | Descrição         |
| --------------------- | ----------------- |
| Código                | TD02              |
| Funcionalidade        | Cadastro de idoso |
| Requisito relacionado | RF03              |
| História relacionada  | HU03              |
| Regras relacionadas   | RN03, RN04, RN09  |
| Falhas relacionadas   | FM03, FM04        |

### Condições e regras

| Condição / Regra          | CT-TD02-01       | CT-TD02-02       | CT-TD02-03            | CT-TD02-04       |
| ------------------------- | ---------------- | ---------------- | --------------------- | ---------------- |
| Nome preenchido           | Sim              | Não              | Sim                   | Sim              |
| Idade informada           | Sim              | Sim              | Sim                   | Sim              |
| Idade maior ou igual a 60 | Sim              | Sim              | Não                   | Sim              |
| Resultado esperado        | Idoso cadastrado | Nome obrigatório | Idade mínima inválida | Idoso cadastrado |

### Casos de teste derivados

| Caso       | Dados de entrada               | Resultado esperado           |
| ---------- | ------------------------------ | ---------------------------- |
| CT-TD02-01 | Nome: José Carlos / Idade: 60  | Idoso cadastrado com sucesso |
| CT-TD02-02 | Nome vazio / Idade: 60         | Nome obrigatório             |
| CT-TD02-03 | Nome: José Carlos / Idade: 59  | Idade mínima inválida        |
| CT-TD02-04 | Nome: Maria Helena / Idade: 61 | Idoso cadastrado com sucesso |

---

# 5. Resumo da cobertura por técnica

| Técnica                         | Testes modelados | Quantidade mínima atendida |
| ------------------------------- | ---------------- | -------------------------- |
| Particionamento de Equivalência | PE01, PE02       | 2 testes                   |
| Análise de Valor de Borda       | BVA01, BVA02     | 2 testes                   |
| Tabela de Decisão               | TD01, TD02       | 2 testes                   |

---

# 6. Relação com requisitos e falhas

| Técnica                         | Teste | Requisito | Falha relacionada |
| ------------------------------- | ----- | --------- | ----------------- |
| Particionamento de Equivalência | PE01  | RF01      | FM01, FM02, FM05  |
| Particionamento de Equivalência | PE02  | RF03      | FM03, FM04        |
| Análise de Valor de Borda       | BVA01 | RF03      | FM04              |
| Análise de Valor de Borda       | BVA02 | RF01      | FM05              |
| Tabela de Decisão               | TD01  | RF01      | FM01, FM02, FM05  |
| Tabela de Decisão               | TD02  | RF03      | FM03, FM04        |

---

# 7. Conclusão

A modelagem dos testes do **CUIDA+** contempla as três técnicas solicitadas: Particionamento de Equivalência, Análise de Valor de Borda e Tabela de Decisão.

Foram definidos pelo menos dois testes para cada técnica, mantendo relação com requisitos, histórias de usuário, regras de negócio e modos de falha identificados na FMEA.

Essa organização permite que os testes sejam planejados de forma clara, rastreável e coerente com os riscos e funcionalidades principais do sistema.
