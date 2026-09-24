Welcome to the Projeto-Biblioteca wiki!

# Biblioteca Digital — Modelo de Caso de Uso

## Diagrama de Caso de Uso

O diagrama abaixo apresenta os atores e os principais casos de uso do sistema Biblioteca Digital.

![Diagrama de Caso de Uso](diagrama-biblioteca-digital.png)

---

# Especificações dos Casos de Uso

## 1. Luna Tozi — RA: 10771378

### Consultar Obras

**Objetivo:**  
Permitir que o usuário consulte as obras disponíveis na biblioteca digital e encontre informações sobre os livros cadastrados.

### Atores
- Usuário
- Bibliotecário

### Pré-condições
- O sistema deve estar disponível.
- As obras devem estar cadastradas no sistema.

### Fluxo Principal

1. O usuário acessa a opção **Consultar Obras**.
2. O sistema apresenta a lista de obras disponíveis.
3. O usuário pode pesquisar uma obra pelo título, autor ou outro dado disponível.
4. O sistema realiza a busca.
5. O sistema apresenta as obras encontradas.
6. O usuário seleciona uma obra.
7. O sistema apresenta os detalhes da obra.

### Fluxos Alternativos

#### A1 — Obra não encontrada

1. O sistema não encontra nenhuma obra correspondente à pesquisa.
2. O sistema informa que nenhuma obra foi encontrada.
3. O usuário pode realizar uma nova pesquisa.

#### A2 — Nenhuma pesquisa informada

1. O usuário acessa a opção **Consultar Obras** sem informar um termo de pesquisa.
2. O sistema apresenta todas as obras disponíveis.

### Pós-condições
- As informações da obra selecionada são apresentadas ao usuário.

---

## 2. Millena Maurer Custódio — RA: 10771373

### Ler obra

| Campo | Especificação |
| :---- | :---- |
| **Nome** | Ler obra |
| **Ator principal** | Usuário |
| **Objetivo** | Permitir que o usuário acesse e realize a leitura de uma obra disponível na Biblioteca Digital. |
| **Pré-condição** | O usuário deve estar utilizando o sistema e a obra deve estar disponível na Biblioteca Digital. |
| **Pós-condição** | A obra selecionada é exibida para leitura do usuário. |
| **Relacionamentos** | `<<include>>` Consultar obras. |

### Fluxo principal

| Usuário | Sistema |
| :---- | :---- |
| 1. Seleciona a funcionalidade “Ler obra”. | |
| | 2. Acionar o caso de uso “Consultar obras”. |
| | 3. Apresentar as obras disponíveis na Biblioteca Digital. |
| 4. Seleciona a obra que deseja ler. | |
| | 5. Verificar a disponibilidade da obra selecionada. |
| | 6. Carregar o conteúdo da obra. |
| | 7. Exibir a obra para leitura. |
| 8. Realiza a leitura da obra. | |

### Fluxo alternativo

| Usuário | Sistema |
| :---- | :---- |
| 4a. Seleciona uma obra que não está disponível para leitura. | |
| | 4a.1. Identificar que a obra está indisponível. |
| | 4a.2. Exibir uma mensagem informando que a obra não pode ser acessada no momento. |
| 4a.3. Seleciona outra obra. | |
| | 4a.4. Retornar ao passo 5 do fluxo principal. |

---

## 3. Nicole Capellato — RA: 10752732

### Salvar livro

| Campo | Especificação |
| :---- | :---- |
| **Nome** | Salvar livro |
| **Ator principal** | Usuário |
| **Objetivo** | Permitir que o usuário salve uma obra para acessá-la posteriormente com mais facilidade. |
| **Pré-condição** | O usuário deve estar utilizando o sistema e a obra deve estar disponível na Biblioteca Digital. |
| **Pós-condição** | A obra selecionada é salva para o usuário. |
| **Relacionamentos** | — |

### Fluxo principal

| Usuário | Sistema |
| :---- | :---- |
| 1. Seleciona a funcionalidade “Consultar obras”. | |
| | 2. Apresenta as obras disponíveis na Biblioteca Digital. |
| 3. Seleciona a obra que deseja salvar. | |
| | 4. Apresenta as informações da obra selecionada. |
| 5. Seleciona a opção “Salvar livro”. | |
| | 6. Verifica a disponibilidade da opção para a obra. |
| | 7. Salva a obra na lista de livros salvos do usuário. |
| | 8. Exibe uma mensagem informando que o livro foi salvo. |

### Fluxo alternativo

#### A1 — Livro já salvo

1. O usuário seleciona a opção “Salvar livro”.
2. O sistema identifica que a obra já está salva.
3. O sistema informa ao usuário que o livro já está salvo.

---

# Integrantes

- **Luna Tozi** — RA: 10771378
- **Millena Maurer Custódio** — RA: 10771373
- **Nicole Capellato** — RA: 10752732

