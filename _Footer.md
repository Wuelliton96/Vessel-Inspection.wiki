## FAQ

> [!NOTE]
> Dúvidas rápidas e links úteis para rodar, testar e fazer deploy.

### Atalhos

- [Documentação (Wiki)](https://github.com/Wuelliton96/Vessel-Inspection/wiki)
- [Resumo](https://github.com/Wuelliton96/Vessel-Inspection/wiki/1.-Resumo)
- [Descrição do Projeto](https://github.com/Wuelliton96/Vessel-Inspection/wiki/2.-Descricao-Projeto)
- [Especificação Técnica](https://github.com/Wuelliton96/Vessel-Inspection/wiki/3.-Especificacao-Tecnica)
- [Testes](https://github.com/Wuelliton96/Vessel-Inspection/wiki/4.-Testes)
- [Apêndices](https://github.com/Wuelliton96/Vessel-Inspection/wiki/5.-Apendices)
- [Deploy](https://github.com/Wuelliton96/Vessel-Inspection/wiki/6.-Deploy)
- [Ferramentas de Qualidade e Observabilidade](https://github.com/Wuelliton96/Vessel-Inspection/wiki/7.-Ferramentas-de-Qualidade-e-Observabilidade)
- [Guia do Usuário](https://github.com/Wuelliton96/Vessel-Inspection/wiki/Guia-do-Usuario)
- [Próximos Passos](https://github.com/Wuelliton96/Vessel-Inspection/wiki/Proximos-Passos)


### Perguntas frequentes

<details>
<summary><strong>Como executo o projeto localmente?</strong></summary>

Pré-requisitos: Node 18+, PostgreSQL 15+.

1. Backend
   - Variáveis mínimas: `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV=development`.
   - Opcional: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, `NEW_RELIC_LICENSE_KEY`.
   - Comandos:
     ```bash
     cd backend
     npm install
     npm run dev
     ```
2. Frontend
   - Variáveis mínimas: `REACT_APP_API_URL=http://localhost:3001`.
   - Comandos:
     ```bash
     cd frontend-react
     npm install
     npm start
     ```
</details>

<details>
<summary><strong>Como rodo os testes e vejo a cobertura?</strong></summary>

Backend (Jest):
```bash
cd backend
npm run test:coverage    # relatórios em backend/coverage/
```
Frontend (Jest):
```bash
cd frontend-react
npm run test:coverage    # relatórios em frontend-react/coverage/
```
</details>

<details>
<summary><strong>Como funciona a autenticação?</strong></summary>

- Login via CPF e senha
- Backend valida credenciais e retorna JWT (expiração: 24h)
- Frontend armazena token e envia no header `Authorization: Bearer <token>`
- Dois níveis de acesso: **Administrador** e **Vistoriador**
</details>

<details>
<summary><strong>Onde estão a API e os schemas?</strong></summary>

- Rotas da API: `backend/routes/` (17 arquivos)
- Schemas do banco (Sequelize): `backend/models/` (19 models)
</details>

<details>
<summary><strong>Como faço o deploy?</strong></summary>

- Frontend: Render (SPA React)
- Backend: AWS Elastic Beanstalk (Node/Express)
- Banco: AWS RDS (PostgreSQL)
- Arquivos: AWS S3
- CI executa build, testes e análise SonarCloud antes do deploy.
</details>

<details>
<summary><strong>Problemas comuns</strong></summary>

- **CORS:** Alinhe `CORS_ORIGIN` no backend com URL do frontend.
- **401 em rotas privadas:** Verifique se o JWT está sendo enviado no header.
- **Upload falha:** Confira permissões do S3 e variáveis AWS.
- **PDF não gera:** Verifique se os dados da vistoria estão completos.
</details>

<details>
<summary><strong>Usuários de teste</strong></summary>

| Perfil | CPF | Senha |
|--------|-----|-------|
| Administrador | 650.347.920-44 | Admin@123 |
| Vistoriador | 142.290.560-87 | Vstoriador@123 |
</details>


## 5. Referências

- Documentação Node.js – https://nodejs.org/
- React Docs – https://react.dev/
- Vite – https://vitejs.dev/
- React Router – https://reactrouter.com/
- TanStack Query – https://tanstack.com/query
- OWASP Secure Coding Practices – https://owasp.org/
- Sequelize ORM – https://sequelize.org/
- Express.js – https://expressjs.com/
- PostgreSQL – https://postgresql.org/

## 6. Apêndices

- Protótipos de Telas
- Diagrama Entidade-Relacionamento (DER) do Banco de Dados
- Exemplo de Laudo PDF Gerado
- Plano de Testes

---

**Centro Universitário Católica de Santa Catarina**

**Estudante:** Wuelliton Christian dos Santos

**Curso:** Engenharia de Software
