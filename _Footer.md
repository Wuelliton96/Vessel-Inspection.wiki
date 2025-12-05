## FAQ

> [!NOTE]
> Duvidas rapidas e links uteis para rodar, testar e fazer deploy.

### Atalhos

- [Documentacao (Wiki)](https://github.com/Wuelliton96/Vessel-Inspection/wiki)
- [Resumo](https://github.com/Wuelliton96/Vessel-Inspection/wiki/1.-Resumo)
- [Descricao do Projeto](https://github.com/Wuelliton96/Vessel-Inspection/wiki/2.-Descricao-Projeto)
- [Especificacao Tecnica](https://github.com/Wuelliton96/Vessel-Inspection/wiki/3.-Especificacao-Tecnica)
- [Testes](https://github.com/Wuelliton96/Vessel-Inspection/wiki/4.-Testes)
- [Apendices](https://github.com/Wuelliton96/Vessel-Inspection/wiki/5.-Apendices)
- [Deploy](https://github.com/Wuelliton96/Vessel-Inspection/wiki/6.-Deploy)
- [Ferramentas de Qualidade e Observabilidade](https://github.com/Wuelliton96/Vessel-Inspection/wiki/7.-Ferramentas-de-Qualidade-e-Observabilidade)
- [Guia do Usuario](https://github.com/Wuelliton96/Vessel-Inspection/wiki/Guia-do-Usuario)
- [Proximos Passos](https://github.com/Wuelliton96/Vessel-Inspection/wiki/Proximos-Passos)


### Perguntas frequentes

<details>
<summary><strong>Como executo o projeto localmente?</strong></summary>

Pre-requisitos: Node 18+, PostgreSQL 15+.

1. Backend
   - Variaveis minimas: `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV=development`.
   - Opcional: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, `NEW_RELIC_LICENSE_KEY`.
   - Comandos:
     ```bash
     cd backend
     npm install
     npm run dev
     ```
2. Frontend
   - Variaveis minimas: `REACT_APP_API_URL=http://localhost:3001`.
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
npm run test:coverage    # relatorios em backend/coverage/
```
Frontend (Jest):
```bash
cd frontend-react
npm run test:coverage    # relatorios em frontend-react/coverage/
```
</details>

<details>
<summary><strong>Como funciona a autenticacao?</strong></summary>

- Login via CPF e senha
- Backend valida credenciais e retorna JWT (expiracao: 24h)
- Frontend armazena token e envia no header `Authorization: Bearer <token>`
- Dois niveis de acesso: **Administrador** e **Vistoriador**
</details>

<details>
<summary><strong>Onde estao a API e os schemas?</strong></summary>

- Rotas da API: `backend/routes/` (17 arquivos)
- Schemas do banco (Sequelize): `backend/models/` (19 models)
</details>

<details>
<summary><strong>Como faco o deploy?</strong></summary>

- Frontend: Render (SPA React)
- Backend: AWS Elastic Beanstalk (Node/Express)
- Banco: AWS RDS (PostgreSQL)
- Arquivos: AWS S3
- CI executa build, testes e analise SonarCloud antes do deploy.
</details>

<details>
<summary><strong>Problemas comuns</strong></summary>

- **CORS:** Alinhe `CORS_ORIGIN` no backend com URL do frontend.
- **401 em rotas privadas:** Verifique se o JWT esta sendo enviado no header.
- **Upload falha:** Confira permissoes do S3 e variaveis AWS.
- **PDF nao gera:** Verifique se templates existem em `PDF/`.
</details>

<details>
<summary><strong>Usuarios de teste</strong></summary>

| Perfil | CPF | Senha |
|--------|-----|-------|
| Administrador | 650.347.920-44 | Admin@123 |
| Vistoriador | 142.290.560-87 | Vstoriador@123 |
</details>


## Referencias

#### Frameworks e Bibliotecas

> [1] **React Documentation.** [react.dev](https://react.dev)
>
> [2] **Express.js Documentation.** [expressjs.com](https://expressjs.com)
>
> [3] **Sequelize ORM.** [sequelize.org](https://sequelize.org)
>
> [4] **PostgreSQL Documentation.** [postgresql.org](https://postgresql.org)
>
> [5] **PDFKit Documentation.** [pdfkit.org](http://pdfkit.org)
>
> [6] **New Relic Documentation.** [docs.newrelic.com](https://docs.newrelic.com)

#### Padroes e Boas Praticas

> [7] **OWASP Top 10 (2021).** [owasp.org/Top10](https://owasp.org/Top10/)
>
> [8] **REST API Design Guidelines (Microsoft).**
>
> [9] **Node.js Best Practices.** [github.com/goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices)
>
> [10] **Clean Code** - Robert C. Martin
>
> [11] **Design Patterns** - Gang of Four

#### Regulamentacoes

> [12] **Lei Geral de Protecao de Dados (LGPD).** Lei nº 13.709/2018
>
> [13] **Marco Civil da Internet.** Lei nº 12.965/2014
>
> [14] **Codigo de Defesa do Consumidor.** Lei nº 8.078/1990

