# Diagramas de Sequência do Sistema — Biblioteca Digital

## 1. Introdução

Esta etapa do projeto Biblioteca Digital tem como objetivo elaborar os Diagramas de Sequência do Sistema (DSS) referentes às especificações de casos de uso desenvolvidas no TG1.

Os diagramas representam as interações entre os atores e o sistema, demonstrando a sequência de solicitações e respostas durante a execução de cada funcionalidade.

Conforme solicitado, os diagramas apresentam apenas os atores, a fronteira do sistema e as mensagens trocadas entre eles, sem detalhar os componentes internos da aplicação.

## 2. Objetivo da modelagem

Os Diagramas de Sequência do Sistema têm como finalidade representar visualmente o comportamento do sistema em resposta às ações realizadas pelos atores.

Para esta entrega, foram considerados os seguintes elementos:

- **Ator:** representa a pessoa que inicia a interação com o sistema.
- **Fronteira do sistema:** representa a Biblioteca Digital como um único elemento.
- **Mensagens:** representam as solicitações realizadas pelo ator e as respostas fornecidas pelo sistema.
- **Fluxos alternativos:** representam situações em que o resultado esperado não ocorre.

## 3. Diagramas de Sequência do Sistema

### 3.1. Consultar obras

**Ator principal:** Usuário.

Este diagrama representa o processo de consulta às obras disponíveis na Biblioteca Digital. O usuário solicita uma consulta, informa os critérios de busca e recebe os resultados apresentados pelo sistema.

**Fluxo principal:**
1. O usuário solicita a consulta de obras.
2. O sistema solicita os critérios de busca.
3. O usuário informa o título, autor ou palavra-chave.
4. O sistema apresenta as obras encontradas.

**Fluxo alternativo:** caso nenhuma obra seja encontrada, o sistema informa que não existem resultados para a consulta realizada.

**Diagrama de sequência:**

![Diagrama de sequência — Consultar obras](ConsultarObra.jpeg)

### 3.2. Incluir obra (digitalização)

**Ator principal:** Bibliotecário.

Este diagrama representa a inclusão de uma nova obra na Biblioteca Digital. O bibliotecário solicita o cadastro, informa os dados necessários e envia o arquivo digital da obra.

**Fluxo principal:**
1. O bibliotecário solicita a inclusão de uma obra.
2. O sistema solicita os dados e o arquivo digital.
3. O bibliotecário informa os dados e envia o arquivo.
4. O sistema confirma a inclusão da obra.

**Fluxo alternativo:** caso os dados ou o arquivo sejam inválidos, o sistema informa o problema encontrado.

**Diagrama de sequência:**

![Diagrama de sequência — Incluir obra](IncluirObra.jpeg)

### 3.3. Ler obra

**Ator principal:** Usuário.

Este diagrama representa a leitura de uma obra digital. O usuário solicita a leitura e recebe as informações da obra antes de confirmar a abertura do conteúdo.

**Fluxo principal:**
1. O usuário solicita a leitura de uma obra.
2. O sistema apresenta as informações da obra.
3. O usuário confirma a abertura.
4. O sistema apresenta o conteúdo digital.

**Fluxo alternativo:** caso a obra esteja indisponível, o sistema informa a impossibilidade de acesso ao conteúdo.

**Diagrama de sequência:**

![Diagrama de sequência — Ler obra](LerObra.jpeg)

### 3.4. Gerar questionário com IA

**Ator principal:** Usuário.

Este diagrama representa a geração de questionários utilizando inteligência artificial. O usuário solicita a funcionalidade, seleciona uma ou mais obras e confirma a geração do questionário.

**Fluxo principal:**
1. O usuário solicita a geração de um questionário.
2. O sistema solicita a seleção das obras.
3. O usuário seleciona uma ou mais obras.
4. O sistema solicita a confirmação da geração.
5. O usuário confirma a solicitação.
6. O sistema apresenta o questionário gerado.

**Fluxo alternativo:** caso ocorra uma falha durante a geração, o sistema informa que não foi possível produzir o questionário.

**Diagrama de sequência:**

![Diagrama de sequência — Gerar questionário com IA](GerarQuestionarioIA.jpeg)

## 4. Diagramas
<img width="483" height="568" alt="ConsultarObras" src="https://github.com/user-attachments/assets/e925555c-9f9a-424f-9ace-af1998cb0989" />
<img width="463" height="592" alt="IncluirObra" src="https://github.com/user-attachments/assets/2655642a-852c-4a2e-b21b-0c3c042fa953" />
<img width="398" height="556" alt="LerObra" src="https://github.com/user-attachments/assets/4881f7ac-afdd-4f70-a6a6-20a4a80553c3" />
<img width="451" height="613" alt="GerarQuestionarioIA" src="https://github.com/user-attachments/assets/a6c9156e-3958-4c3b-a26c-29373c92a5c9" />
