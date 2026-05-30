<html>
<body>
<!--StartFragment--><html><head></head><body><h1>14 - Evidências e Relatórios</h1><p>Esta página centraliza as evidências e os relatórios dos testes realizados no projeto <strong>CUIDA+</strong>. As evidências demonstram a execução prática dos testes de API no <strong>Postman</strong> e dos testes automatizados de interface com <strong>Robot Framework</strong> e <strong>SeleniumLibrary</strong>.</p><hr><h2>1. Objetivo das evidências</h2><p>As evidências têm como objetivo comprovar que os testes planejados foram executados e que os resultados obtidos foram registrados de forma organizada.</p><p>No contexto da disciplina <strong>Teste de Software</strong>, as evidências demonstram a ligação entre:</p><ul><li><p>requisitos do sistema;</p></li><li><p>regras de negócio;</p></li><li><p>histórias de usuário;</p></li><li><p>técnicas de modelagem;</p></li><li><p>casos de teste;</p></li><li><p>implementação dos testes;</p></li><li><p>resultados obtidos;</p></li><li><p>validação do comportamento esperado.</p></li></ul><hr><h2>2. Organização dos arquivos no repositório</h2><p>As evidências foram organizadas no repositório na pasta:</p><pre><code class="language-text">teste evidencias/
</code></pre><p>Arquivos principais registrados:</p><pre><code class="language-text">teste evidencias/
    CT-API-01-1-cadastro-dados-validos.png
    CT-API-01-2-nome-obrigatorio.png
    CT-API-01-3-email-invalido.png
    CT-API-01-4-senha-invalida.png
    CT-API-03-1-idade-abaixo-limite.png
    CT-API-03.2 - Idade no limite permitido.png
    CT-API-03.3 - Idade acima do limite permitido.png
    CT-API-03.4 - Nome obrigatório.png
    CT-UI-01-e-CT-UI-03-resultado-robot-framework.png
</code></pre><hr><h2>3. Evidências dos testes de API</h2><p>Os testes de API foram executados no <strong>Postman</strong>, utilizando a collection disponível no repositório:</p><pre><code class="language-text">postman/CUIDA.postman_collection_corrigida.json
</code></pre><p>Foram testados os endpoints:</p><pre><code class="language-text">POST /api/usuarios
POST /api/idosos
</code></pre><h3>Teste de API 1 — Cadastro de usuário</h3><p>Página relacionada:</p><p><a href="https://github.com/goncalves-26/cuida-teste-software/wiki/10-%E2%80%90-Testes-de-API-%E2%80%90-Teste-1">10 - Testes de API - Teste 1</a></p><p>Casos executados:</p>
Código | Cenário | Resultado
-- | -- | --
CT-API-01.1 | Cadastro com dados válidos | Aprovado
CT-API-01.2 | Nome obrigatório | Aprovado
CT-API-01.3 | E-mail inválido | Aprovado
CT-API-01.4 | Senha inválida | Aprovado

<hr><h2>6. Conclusão</h2><p>As evidências registradas demonstram que os testes de API e os testes automatizados de interface foram executados com sucesso no ambiente local.</p><p>Os resultados obtidos mostram que as funcionalidades de cadastro de usuário e cadastro de idoso responderam conforme o comportamento esperado, validando as regras de negócio relacionadas a campos obrigatórios, formato de e-mail, senha, confirmação de senha e idade mínima para cadastro de idoso.</p><p>Dessa forma, as evidências comprovam a execução prática dos testes planejados e reforçam a rastreabilidade entre requisitos, regras de negócio, casos de teste e resultados obtidos.</p></body></html><!--EndFragment-->
</body>
</html># 14 - Evidências e Relatórios

Esta página centraliza as evidências e os relatórios dos testes realizados no projeto **CUIDA+**. As evidências demonstram a execução prática dos testes de API no **Postman** e dos testes automatizados de interface com **Robot Framework** e **SeleniumLibrary**.

---

## 1. Objetivo das evidências

As evidências têm como objetivo comprovar que os testes planejados foram executados e que os resultados obtidos foram registrados de forma organizada.

No contexto da disciplina **Teste de Software**, as evidências demonstram a ligação entre:

* requisitos do sistema;
* regras de negócio;
* histórias de usuário;
* técnicas de modelagem;
* casos de teste;
* implementação dos testes;
* resultados obtidos;
* validação do comportamento esperado.

---

## 2. Organização dos arquivos no repositório

As evidências foram organizadas no repositório na pasta:

```text
teste evidencias/
```

Arquivos principais registrados:

```text
teste evidencias/
    CT-API-01-1-cadastro-dados-validos.png
    CT-API-01-2-nome-obrigatorio.png
    CT-API-01-3-email-invalido.png
    CT-API-01-4-senha-invalida.png
    CT-API-03-1-idade-abaixo-limite.png
    CT-API-03.2 - Idade no limite permitido.png
    CT-API-03.3 - Idade acima do limite permitido.png
    CT-API-03.4 - Nome obrigatório.png
    CT-UI-01-e-CT-UI-03-resultado-robot-framework.png
```

---

## 3. Evidências dos testes de API

Os testes de API foram executados no **Postman**, utilizando a collection disponível no repositório:

```text
postman/CUIDA.postman_collection_corrigida.json
```

Foram testados os endpoints:

```text
POST /api/usuarios
POST /api/idosos
```

### Teste de API 1 — Cadastro de usuário

Página relacionada:

[[10 - Testes de API - Teste 1](https://github.com/goncalves-26/cuida-teste-software/wiki/10-%E2%80%90-Testes-de-API-%E2%80%90-Teste-1)](https://github.com/goncalves-26/cuida-teste-software/wiki/10-%E2%80%90-Testes-de-API-%E2%80%90-Teste-1)

Casos executados:

| Código      | Cenário                    | Resultado |
| ----------- | -------------------------- | --------- |
| CT-API-01.1 | Cadastro com dados válidos | Aprovado  |
| CT-API-01.2 | Nome obrigatório           | Aprovado  |
| CT-API-01.3 | E-mail inválido            | Aprovado  |
| CT-API-01.4 | Senha inválida             | Aprovado  |

Evidências:

![CT-API-01.1 - Cadastro com dados válidos](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-1-cadastro-dados-validos.png)

![CT-API-01.2 - Nome obrigatório](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-2-nome-obrigatorio.png)

![CT-API-01.3 - E-mail inválido](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-3-email-invalido.png)

![CT-API-01.4 - Senha inválida](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-01-4-senha-invalida.png)

---

### Teste de API 2 — Cadastro de idoso

Página relacionada:

[[11 - Testes de API - Teste 2](https://github.com/goncalves-26/cuida-teste-software/wiki/11-%E2%80%90-Testes-de-API-%E2%80%90-Teste-2)](https://github.com/goncalves-26/cuida-teste-software/wiki/11-%E2%80%90-Testes-de-API-%E2%80%90-Teste-2)

Casos executados:

| Código      | Cenário                                | Resultado |
| ----------- | -------------------------------------- | --------- |
| CT-API-03.1 | Idade abaixo do limite mínimo          | Aprovado  |
| CT-API-03.2 | Idade no limite permitido              | Aprovado  |
| CT-API-03.3 | Idade acima do limite mínimo permitido | Aprovado  |
| CT-API-03.4 | Nome obrigatório                       | Aprovado  |

Evidências:

![CT-API-03.1 - Idade abaixo do limite mínimo](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03-1-idade-abaixo-limite.png)

![CT-API-03.2 - Idade no limite permitido](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.2%20-%20Idade%20no%20limite%20permitido.png)

![CT-API-03.3 - Idade acima do limite mínimo permitido](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.3%20-%20Idade%20acima%20do%20limite%20permitido.png)

![CT-API-03.4 - Nome obrigatório](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-API-03.4%20-%20Nome%20obrigat%C3%B3rio.png)

---

## 4. Evidências dos testes automatizados de interface

Os testes automatizados de interface foram executados com **Robot Framework** e **SeleniumLibrary**, utilizando o navegador Google Chrome.

Arquivos dos testes no repositório:

```text
robot-tests/cadastro_usuario.robot
robot-tests/cadastro_idoso.robot
```

Comandos utilizados para execução:

```bash
python -m robot cadastro_usuario.robot
python -m robot cadastro_idoso.robot
```

Durante a execução, o Robot Framework gerou localmente os arquivos:

```text
output.xml
log.html
report.html
```

Esses arquivos são gerados automaticamente durante a execução local e não precisam ser versionados no repositório, pois a evidência principal foi registrada por meio de print da execução.

---

### Teste de Interface 1 — Cadastro de usuário

Página relacionada:

[[12 - Testes de Interface - Teste 1](https://github.com/goncalves-26/cuida-teste-software/wiki/12-%E2%80%90-Testes-de-Interface-%E2%80%90-Teste-1)](https://github.com/goncalves-26/cuida-teste-software/wiki/12-%E2%80%90-Testes-de-Interface-%E2%80%90-Teste-1)

Casos executados:

| Código     | Cenário                    | Resultado |
| ---------- | -------------------------- | --------- |
| CT-UI-01.1 | Cadastro com dados válidos | Aprovado  |
| CT-UI-01.2 | Nome obrigatório           | Aprovado  |
| CT-UI-01.3 | E-mail inválido            | Aprovado  |
| CT-UI-01.4 | Senha inválida             | Aprovado  |
| CT-UI-01.5 | Senhas diferentes          | Aprovado  |

Resultado final:

| Total de testes | Aprovados | Reprovados |
| --------------: | --------: | ---------: |
|               5 |         5 |          0 |

---

### Teste de Interface 2 — Cadastro de idoso

Página relacionada:

[[13 - Testes de Interface - Teste 2](https://github.com/goncalves-26/cuida-teste-software/wiki/13-%E2%80%90-Testes-de-Interface-%E2%80%90-Teste-2)](https://github.com/goncalves-26/cuida-teste-software/wiki/13-%E2%80%90-Testes-de-Interface-%E2%80%90-Teste-2)

Casos executados:

| Código     | Cenário                                             | Resultado |
| ---------- | --------------------------------------------------- | --------- |
| CT-UI-03.1 | Cadastro com idade abaixo do limite mínimo          | Aprovado  |
| CT-UI-03.2 | Cadastro com idade no limite permitido              | Aprovado  |
| CT-UI-03.3 | Cadastro com idade acima do limite mínimo permitido | Aprovado  |
| CT-UI-03.4 | Cadastro sem nome                                   | Aprovado  |

Resultado final:

| Total de testes | Aprovados | Reprovados |
| --------------: | --------: | ---------: |
|               4 |         4 |          0 |

---

### Evidência da execução dos testes de interface

A evidência abaixo mostra a execução dos testes automatizados com Robot Framework, indicando que os testes de cadastro de usuário e cadastro de idoso foram executados com sucesso.

![Resultado dos testes automatizados de interface](https://raw.githubusercontent.com/goncalves-26/cuida-teste-software/main/teste%20evidencias/CT-UI-01-e-CT-UI-03-resultado-robot-framework.png)

---

## 5. Resumo geral dos resultados

| Tipo de teste                   | Ferramenta                        | Quantidade de testes | Aprovados | Reprovados |
| ------------------------------- | --------------------------------- | -------------------: | --------: | ---------: |
| API - Cadastro de usuário       | Postman                           |                    4 |         4 |          0 |
| API - Cadastro de idoso         | Postman                           |                    4 |         4 |          0 |
| Interface - Cadastro de usuário | Robot Framework + SeleniumLibrary |                    5 |         5 |          0 |
| Interface - Cadastro de idoso   | Robot Framework + SeleniumLibrary |                    4 |         4 |          0 |

Total geral:

| Total de testes | Aprovados | Reprovados |
| --------------: | --------: | ---------: |
|              17 |        17 |          0 |

---

## 6. Conclusão

As evidências registradas demonstram que os testes de API e os testes automatizados de interface foram executados com sucesso no ambiente local.

Os resultados obtidos mostram que as funcionalidades de cadastro de usuário e cadastro de idoso responderam conforme o comportamento esperado, validando as regras de negócio relacionadas a campos obrigatórios, formato de e-mail, senha, confirmação de senha e idade mínima para cadastro de idoso.

Dessa forma, as evidências comprovam a execução prática dos testes planejados e reforçam a rastreabilidade entre requisitos, regras de negócio, casos de teste e resultados obtidos.