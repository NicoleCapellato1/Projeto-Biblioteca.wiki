# Modelagem de Domínio — Biblioteca Digital
![Diagrama de domínio - Biblioteca Digital](./Diagrama%20de%20dominio%20-%20Biblioteca%20Digital.drawio.png)
## Entidades do domínio

### Usuário (`Usuario`)

Representa uma pessoa cadastrada no sistema que pode interagir com as obras da biblioteca digital.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do usuário. |
| `nome` | `String` | Nome do usuário. |
| `email` | `String` | Endereço de e-mail do usuário. |
| `senha` | `String` | Credencial utilizada para autenticação. |

**Responsabilidades:**
- Salvar obras de interesse.
- Escrever comentários sobre as obras.
- Solicitar a geração de resumos por IA.

### Bibliotecário (`Bibliotecario`)

Representa o responsável pelo gerenciamento do acervo da biblioteca digital.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do bibliotecário. |
| `nome` | `String` | Nome do bibliotecário. |
| `email` | `String` | Endereço de e-mail do bibliotecário. |
| `senha` | `String` | Credencial utilizada para autenticação. |

**Responsabilidades:**
- Gerenciar as obras cadastradas na biblioteca.

### Obra (`Obra`)

Representa um livro ou outro material disponibilizado no acervo digital.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único da obra. |
| `titulo` | `String` | Título da obra. |
| `autor` | `String` | Nome do autor da obra. |
| `descricao` | `String` | Descrição ou apresentação da obra. |
| `anoPublicacao` | `int` | Ano de publicação. |
| `arquivoDigital` | `String` | Referência ou caminho do arquivo digital. |

**Responsabilidades:**
- Representar os materiais do acervo.
- Receber comentários dos usuários.
- Servir como base para a geração de resumos e questionários.
- Ser gerenciada pelos bibliotecários.

### Livro Salvo (`LivroSalvo`)

Representa o registro de uma obra salva por um usuário para consulta posterior.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do registro. |
| `dataSalvamento` | `date` | Data em que a obra foi salva. |

**Responsabilidades:**
- Registrar as obras salvas pelos usuários.
- Manter a data em que cada obra foi adicionada à lista de salvos.

Essa entidade permite representar a relação entre usuários e obras, mantendo informações específicas sobre cada salvamento.

### Comentário (`Comentario`)

Representa uma manifestação escrita por um usuário sobre uma obra.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do comentário. |
| `texto` | `String` | Conteúdo textual do comentário. |
| `data` | `date` | Data de criação do comentário. |

**Responsabilidades:**
- Registrar opiniões e observações dos usuários.
- Associar o conteúdo publicado ao usuário que o escreveu e à obra comentada.

### Resumo por IA (`ResumoIA`)

Representa um resumo de conteúdo gerado por Inteligência Artificial a partir de uma obra.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do resumo. |
| `conteudo` | `String` | Texto do resumo gerado. |
| `dataGeracao` | `date` | Data de geração do resumo. |

**Responsabilidades:**
- Armazenar o conteúdo dos resumos gerados.
- Registrar a data de geração.
- Associar o resumo à obra de origem e à solicitação do usuário.

### Questionário (`Questionario`)

Representa um conjunto de questões relacionado a uma obra, com o objetivo de apoiar o aprendizado e a revisão do conteúdo.

**Atributos:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador único do questionário. |
| `titulo` | `String` | Título do questionário. |
| `dataGeracao` | `date` | Data de geração do questionário. |

**Responsabilidades:**
- Registrar questionários associados às obras.
- Permitir a utilização de questionários como recurso complementar de aprendizagem.

> **Observação:** o diagrama não apresenta uma entidade específica para as perguntas e respostas dos questionários. Caso seja necessário armazenar cada questão, suas alternativas e o gabarito, essas estruturas poderão ser incluídas em uma evolução da modelagem.

## Relacionamentos entre as entidades

### Usuário e Livro Salvo

Um usuário pode salvar várias obras, e cada registro de livro salvo está associado a um usuário.

- Um `Usuario` pode possuir zero ou vários registros de `LivroSalvo`.
- Cada `LivroSalvo` está associado a um usuário.

### Livro Salvo e Obra

Os registros de livros salvos fazem referência às obras disponíveis no acervo.

- Uma `Obra` pode estar presente em vários registros de `LivroSalvo`.
- Cada registro de `LivroSalvo` referencia uma obra.

Essa relação permite que diferentes usuários salvem a mesma obra.

### Usuário e Comentário

Os usuários podem publicar comentários sobre as obras.

- Um `Usuario` pode escrever zero ou vários `Comentario`.
- Cada comentário é escrito por um usuário.

### Comentário e Obra

Os comentários são vinculados às obras do acervo.

- Uma `Obra` pode receber zero ou vários comentários.
- Cada comentário está associado a uma obra.

### Bibliotecário e Obra

Os bibliotecários são responsáveis pelo gerenciamento do acervo.

- Um `Bibliotecario` pode gerenciar várias obras.
- Cada obra está associada a um bibliotecário responsável, conforme a multiplicidade apresentada no diagrama.

### Usuário e Resumo por IA

Os usuários podem solicitar a geração de resumos por IA.

- Um `Usuario` pode solicitar zero ou vários `ResumoIA`.
- Cada resumo está associado ao usuário que originou a solicitação.

### Resumo por IA e Obra

Os resumos são gerados a partir de obras do acervo.

- Uma `Obra` pode originar vários resumos.
- Cada resumo referencia uma obra de origem.

### Obra e Questionário

Os questionários são utilizados em conjunto com as obras.

- Uma `Obra` pode estar associada a um ou vários `Questionario`.
- Cada questionário está vinculado a uma obra.

## Regras de negócio

Com base nas entidades e nos relacionamentos apresentados, são propostas as seguintes regras de negócio:

- Cada usuário deve possuir um identificador único.
- Cada bibliotecário deve possuir um identificador único.
- Cada obra deve possuir um identificador único e informações suficientes para sua identificação no acervo.
- Um usuário pode salvar a mesma obra conforme as regras de persistência definidas para a funcionalidade.
- Todo comentário deve estar associado a um usuário e a uma obra.
- Todo resumo gerado por IA deve estar associado à obra de origem e ao usuário solicitante.
- Todo questionário deve estar relacionado a uma obra.
- O gerenciamento das obras deve respeitar as permissões atribuídas aos bibliotecários.
- As datas de salvamento, publicação de comentários e geração de conteúdo devem ser registradas quando as respectivas operações ocorrerem.
- As credenciais utilizadas para autenticação devem ser armazenadas de forma segura, preferencialmente com senhas protegidas por hash.

As regras acima constituem uma proposta inicial e devem ser validadas de acordo com os requisitos funcionais do sistema.
![alt](url)