# crud_relatorio
Crud e relatorio de dados escola
PROMPT

Entendido. Para garantir que todas as suas solicitações sejam atendidas e a versão final do projeto seja gerada sem erros, preparei um prompt completo e detalhado. Ele consolida todas as suas necessidades, desde a estrutura básica do CRUD e do gerador de relatórios até os ajustes mais específicos de layout e funcionalidade.

Você pode copiar e colar este prompt para gerar o código final da aplicação.

---

### **Prompt Completo para Geração da Versão Final**

"Considerando o arquivo CSV 'GERAL.csv' fornecido, o objetivo é criar uma aplicação web local com funcionalidades de CRUD (Create, Read, Update, Delete) e um gerador de relatórios.

**1. Configuração do Servidor e Banco de Dados (Backend):**
* Utilizar Node.js com as bibliotecas `express`, `body-parser` e `better-sqlite3`.
* O servidor deve rodar na porta 3000.
* Ao iniciar, o servidor deve ler o arquivo `GERAL.csv` usando a codificação `latin1` para tratar corretamente caracteres especiais, como "º".
* O servidor deve criar e popular um banco de dados SQLite (`dados_alunos.db`) com os dados do CSV, mapeando corretamente todas as colunas.
* Deve-se criar APIs REST para as operações de CRUD:
    * **GET /api/alunos:** Retorna a lista completa de alunos. Deve aceitar um parâmetro de busca (`?q=`) para filtrar por nome ou turma.
    * **GET /api/alunos/:id:** Retorna os dados de um aluno específico pelo seu ID.
    * **POST /api/alunos:** Adiciona um novo aluno ao banco de dados.
    * **PUT /api/alunos/:id:** Atualiza os dados de um aluno existente.
    * **DELETE /api/alunos/:id:** Exclui um aluno do banco de dados.
* Uma API para o gerador de relatórios (`POST /api/relatorio`) deve ser implementada, aceitando colunas, filtros e ordenação, e retornando os dados correspondentes.

**2. Interface do Usuário (Frontend):**
* Desenvolver a interface com HTML, CSS e JavaScript, com uma aparência consistente com o 'EletroCRUD'.
* A aplicação deve ter duas abas navegáveis: "CRUD de Alunos" e "Gerador de Relatórios".

**3. Funcionalidades da Aba "CRUD de Alunos":**
* Exibir uma tabela com a lista de alunos (colunas: Nome, Turma, Situação e Ações).
* Incluir botões de ação:
    * **[Incluir Novo Aluno]:** Exibe um formulário completo para a inserção de um novo aluno.
    * **[Pesquisar]:** Filtra a lista de alunos na tabela com base no nome ou turma digitado.
    * **[Editar]:** Para cada linha na tabela, um botão 'Editar' deve preencher o formulário com os dados do aluno selecionado.
    * **[Deletar]:** Para cada linha, um botão 'Deletar' deve excluir o aluno após uma confirmação.
* O formulário de CRUD deve estar oculto por padrão e ser exibido ao clicar em "Incluir" ou "Editar".

**4. Funcionalidades da Aba "Gerador de Relatórios":**
* **Menu de Tipos de Relatórios:** Um menu suspenso deve conter as seguintes opções:
    * Alunos com Faltas
    * Alunos em Defasagem
    * Alunos ENEE
    * Por Sexo
    * Por Bolsa Escola
    * Por Responsáveis
* **Critérios de Seleção - Turma:** As turmas devem ser apresentadas como checkboxes, organizados em linhas separadas (ex: 6º Ano em uma linha, 7º Ano em outra). Deve haver botões **"Marcar Todos"** e **"Limpar"** para controlar a seleção.
* **Critérios de Seleção - Outros:** Devem haver menus suspensos para filtrar por 'Situação' e 'Turno'.
* **Filtros Específicos:** Deve ser possível adicionar filtros personalizados para qualquer coluna.
* **Geração e Exibição do Relatório:**
    * Ao clicar em **"Gerar Relatório"**, a tabela de resultados deve ser preenchida com as colunas e filtros selecionados.
    * **Relatório por Sexo:** Deve exibir as colunas 'Turma', 'Código', 'Nome do Aluno', 'Data de Nascimento', 'Idade', 'Sexo', e um rodapé com a totalização de alunos por sexo.
    * **Relatório por Bolsa Escola:** Deve exibir as colunas 'Turma', 'Código', 'Nome do Aluno', 'Data de Nascimento', 'Idade', 'Bolsa Escola', e um rodapé com a totalização por tipo de bolsa.
    * **Relatório por Responsáveis:** Deve exibir as colunas 'Turma', 'Código', 'Nome do Aluno', 'Data de Nascimento', 'Idade', 'Endereço', 'Telefone', 'Responsáveis'.

**5. Estrutura de Arquivos:**
* Todos os arquivos (`server.js`, `index.html`, `styles.css`, `app.js`, `GERAL.csv`) devem estar no mesmo diretório.

O código deve ser limpo, comentado e seguir as melhores práticas de desenvolvimento, garantindo que todas as solicitações acima sejam atendidas de forma precisa e funcional na versão final da aplicação."
