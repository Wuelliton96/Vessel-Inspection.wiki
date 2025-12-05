Bem-vindo(a) ao Guia do Usuario do SGVN! Este guia explica como navegar, gerenciar vistorias, criar laudos e administrar o sistema.

---

## Acesso a Plataforma

- **URL principal:** https://sgvn.onrender.com
- **Requisitos do navegador:**
  - Google Chrome (recomendado)
  - Mozilla Firefox
  - Microsoft Edge
  - Safari
  - Internet Explorer nao e suportado

## Para quem e

- **Administradores:** Gestores que coordenam as operacoes de vistoria.
- **Vistoriadores:** Profissionais em campo que realizam as vistorias.

## Comece em 3 passos

1. **Entre no sistema**
   Acesse a tela de login e insira seu CPF e senha.

2. **Visualize suas vistorias**
   No dashboard, veja as vistorias pendentes ou em andamento.

3. **Execute a vistoria ou crie uma nova**
   - Para vistoriadores: clique na vistoria atribuida e comece a capturar fotos.
   - Para admins: crie novas vistorias e atribua a vistoriadores.

---

## Visao Geral

- **O que e:** O SGVN e uma plataforma para gerenciamento de vistorias nauticas, conectando vistoriadores, administradores e seguradoras.
- **Como funciona:** Administradores cadastram embarcacoes, clientes e criam vistorias. Vistoriadores executam as vistorias capturando fotos. O sistema gera laudos automaticamente.

---

## Acesso e Conta

- **Login:** Acesse com CPF e senha.
- **Seguranca:** A autenticacao usa JWT; evite compartilhar suas credenciais.
- **Sair:** Clique em "Sair" no menu para encerrar a sessao.
- **Atualizar senha:** Disponivel em Configuracoes ou apos primeiro login.

---

## Navegacao e Paginas Principais

### Para Administradores

| Pagina | Funcao |
|--------|--------|
| Dashboard | Estatisticas e metricas gerais |
| Vistorias | Lista e gestao de todas as vistorias |
| Nova Vistoria | Criar nova vistoria |
| Embarcacoes | CRUD de embarcacoes |
| Clientes | CRUD de clientes |
| Seguradoras | CRUD de seguradoras |
| Usuarios | Gestao de usuarios |
| Pagamentos | Lotes de pagamento |
| Auditoria | Logs do sistema |

### Para Vistoriadores

| Pagina | Funcao |
|--------|--------|
| Dashboard | Vistorias atribuidas |
| Minhas Vistorias | Lista de vistorias pendentes/em andamento |
| Executar Vistoria | Captura de fotos e preenchimento de dados |
| Laudo | Preenchimento e geracao de PDF |

---

## Fluxo de Vistoria (Passo a Passo)

### 1. Criar Vistoria (Admin)

1. Acesse "Nova Vistoria"
2. Selecione a embarcacao (ou cadastre uma nova)
3. Selecione o local da vistoria
4. Atribua um vistoriador
5. Preencha dados do acompanhante e corretora (opcional)
6. Salve a vistoria (status: Pendente)

### 2. Executar Vistoria (Vistoriador)

1. Acesse "Minhas Vistorias"
2. Clique na vistoria pendente
3. Inicie a vistoria (status muda para "Em Andamento")
4. Capture as fotos seguindo o checklist obrigatorio
5. Cada tipo de embarcacao tem fotos obrigatorias diferentes
6. Apos capturar todas as fotos, conclua a vistoria

### 3. Gerar Laudo

1. Acesse a vistoria concluida
2. Clique em "Gerar Laudo"
3. Preencha os 11 secoes do formulario:
   - Identificacao
   - Dados da Embarcacao
   - Casco
   - Motor e Propulsao
   - Sistema Eletrico
   - Equipamentos de Fundeio
   - Instrumentos e Navegacao
   - Combate a Incendio
   - Condicao Geral
   - Checklists
   - Configuracao
4. Salve como rascunho ou gere o PDF
5. O laudo pode ser visualizado, baixado ou editado

### 4. Aprovar Vistoria (Admin)

1. Revise o laudo gerado
2. Aprove a vistoria (status: Aprovada)
3. O laudo esta pronto para envio a seguradora

---

## Upload de Fotos

- **Checklist:** Cada tipo de embarcacao tem fotos obrigatorias
- **Formatos:** JPG, PNG
- **Otimizacao:** Fotos sao automaticamente otimizadas (Sharp)
- **Armazenamento:** AWS S3

### Fotos Obrigatorias (Exemplo - Jet Ski)

- Proa
- Popa
- Lateral esquerda
- Lateral direita
- Motor
- Interior
- Numero de serie
- Documentos

---

## Dashboard

### Administrador

- Total de vistorias
- Vistorias por status
- Ranking de vistoriadores
- Valores arrecadados/pendentes

### Vistoriador

- Vistorias atribuidas
- Vistorias concluidas no mes
- Valores a receber

---

## Permissoes e Acessos

| Funcao | Admin | Vistoriador |
|--------|-------|-------------|
| Dashboard | Completo | Proprio |
| Criar vistoria | Sim | Nao |
| Executar vistoria | Nao | Sim |
| Gerar laudo | Sim | Sim |
| Aprovar vistoria | Sim | Nao |
| CRUD Embarcacoes | Sim | Nao |
| CRUD Clientes | Sim | Nao |
| CRUD Usuarios | Sim | Nao |
| Ver pagamentos | Sim | Proprio |

---

## Duvidas Comuns

**Nao consigo entrar:**
- Verifique CPF e senha
- Certifique-se de que sua conta esta ativa
- Contate o administrador

**Faltam fotos no checklist:**
- O sistema indica quais fotos faltam
- Capture todas as obrigatorias antes de concluir

**Laudo nao gera PDF:**
- Verifique se todos os campos obrigatorios estao preenchidos
- Tente novamente ou contate suporte

**Erro de conexao:**
- Verifique sua internet
- Recarregue a pagina
- Se persistir, aguarde alguns minutos

---

## Glossario Rapido

- **Vistoria:** Inspecao tecnica de uma embarcacao
- **Laudo:** Documento tecnico gerado apos a vistoria
- **Checklist:** Lista de fotos obrigatorias
- **Status:** Estado atual da vistoria no workflow

---

## Atualizacoes do Guia

Este guia pode mudar conforme novas funcionalidades sao lancadas. Consulte-o periodicamente.

