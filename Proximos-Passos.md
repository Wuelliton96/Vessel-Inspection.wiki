## 4. Próximos Passos e Cronograma de Execução

Para garantir a entrega do projeto SGVN dentro do prazo estipulado, o desenvolvimento foi dividido em fases, com foco em entregas contínuas.

### Fases do Projeto

**Fundação e Estruturação (Agosto):** Foco em finalizar o design, estruturar o ambiente de desenvolvimento e criar a base de dados e as rotas essenciais da API.

**Desenvolvimento do Core Funcional (Setembro):** Implementação das funcionalidades centrais para os usuários, como autenticação, gerenciamento de vistorias e a lógica de negócio principal no backend.

**Funcionalidades de Campo e Geração de Laudos (Outubro):** Desenvolvimento da interface do vistoriador para coleta de dados em campo e implementação do serviço de geração automática de laudos em PDF.

**Finalização, Testes e Refinamento (Novembro):** Construção do dashboard administrativo, realização de testes integrados, correções de bugs e preparação da documentação final do projeto.

**Entrega e Apresentação (Início de Dezembro):** Consolidação do projeto, revisão final e preparação para a entrega e apresentação.

---

### Cronograma Detalhado (Agosto - Dezembro 2025)

#### Mês: Agosto

**Semanas 1 e 2:**
- Atividades: Design e Arquitetura - Finalizar o protótipo de todas as telas no Figma.
- Entregáveis: Protótipo navegável completo.

**Semanas 3 e 4:**
- Atividades: Estruturação do Backend e BD - Configurar o ambiente Node.js, estruturar o banco de dados PostgreSQL e iniciar a API RESTful com Sequelize.
- Entregáveis: Repositório no GitHub criado, schema do banco de dados implementado e rotas iniciais da API definidas.

#### Mês: Setembro

**Semanas 1 e 2:**
- Atividades: Módulo de Autenticação e Usuários - Implementar as funcionalidades de login, controle de acesso (RBAC) e gerenciamento de vistoriadores (CRUD). Usar JWT e bcryptjs para segurança.
- Entregáveis: Telas de login e gestão de vistoriadores funcionais. Endpoints da API protegidos.

**Semanas 3 e 4:**
- Atividades: Gerenciamento de Vistorias (Admin) - Desenvolver as funcionalidades para o Administrador criar, designar, editar e visualizar o status das vistorias.
- Entregáveis: Interface Administrador para gerenciar o ciclo de vida das vistorias.

#### Mês: Outubro

**Semanas 1 e 2:**
- Atividades: Execução da Vistoria (Vistoriador) - Desenvolver a interface responsiva para o Vistoriador preencher o formulário/checklist, fazer upload de fotos e salvar rascunhos.
- Entregáveis: Módulo de execução de vistoria funcional em dispositivos móveis.

**Semanas 3 e 4:**
- Atividades: Geração de Laudos em PDF - Implementar o serviço no backend para gerar o laudo em PDF automaticamente ao concluir a vistoria.
- Entregáveis: Geração de laudos em PDF com dados reais da vistoria.

#### Mês: Novembro

**Semanas 1 e 2:**
- Atividades: Dashboard e Pesquisa - Construir o painel administrativo com gráficos e métricas e implementar as funcionalidades de pesquisa e histórico.
- Entregáveis: Dashboard funcional e sistema de busca implementado.

**Semanas 3 e 4:**
- Atividades: Testes e Refinamento - Realizar testes completos dos fluxos de trabalho (do início ao fim). Corrigir bugs, refinar a interface (UX/UI) e validar todos os requisitos.
- Entregáveis: Relatório de testes, lista de bugs corrigidos e aplicação estável.

#### Mês: Dezembro

**Semana 1:**
- Atividades: Documentação e Preparação para Entrega - Finalizar a documentação do projeto, preparar os materiais de apresentação e realizar o deploy da aplicação.
- Entregáveis: Documento do projeto finalizado e apresentação pronta.

---

### Status de Implementação

| Fase | Status |
|------|--------|
| Design e Arquitetura | ✅ Concluído |
| Estruturação Backend e BD | ✅ Concluído |
| Autenticação e Usuários | ✅ Concluído |
| Gerenciamento de Vistorias | ✅ Concluído |
| Execução da Vistoria | ✅ Concluído |
| Geração de Laudos PDF | ✅ Concluído |
| Dashboard e Pesquisa | ✅ Concluído |
| Testes e Refinamento | ✅ Concluído |
| Deploy | ✅ Concluído |
| Documentação | ✅ Concluído |
| **Apresentação** | ⏳ Pendente |

---

### Critérios de Avaliação

| Critério | Status | Observação |
|----------|--------|------------|
| Projeto em produção | ✅ Concluído | AWS + Render |
| Deploy automático | ✅ Concluído | GitHub Actions |
| Cobertura de testes | ✅ Concluído | 75% backend, 25% frontend |
| Análise de código | ✅ Concluído | SonarCloud |
| Monitoramento | ✅ Concluído | New Relic APM |

---

**Sistema pronto para apresentação!**
