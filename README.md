# clone-tabnews

**Português** · [English](README.en.md)

Clone do [TabNews](https://www.tabnews.com.br) feito do zero no [curso.dev](https://curso.dev), escrevendo tudo à mão para entender cada camada: banco de dados, migrations, autenticação, testes, CI e infraestrutura.

Este projeto tem uma segunda versão, feita com agentes de IA: [clone-tabnews-ia](https://github.com/luccas-fialho/clone-tabnews-ia). Os dois juntos estão no meu [portfólio](https://luccasfialho.vercel.app/projetos/clone-tabnews).

🔗 **Demo:** [clone-tabnews-luccas.vercel.app](https://clone-tabnews-luccas.vercel.app)

## O que tem aqui

- **API versionada** em Next.js (`/api/v1`): status, migrations, usuários e sessões
- **PostgreSQL** rodando em Docker Compose, com migrations controladas pela própria API (node-pg-migrate)
- **Usuários** com cadastro, edição e senha em hash (bcrypt)
- **Autenticação por sessão** com cookie
- **Camada própria** de controller e de erros, com respostas padronizadas
- **Testes de integração** com Jest em cada endpoint, rodando contra um banco real. Um orquestrador sobe os serviços e limpa o banco antes dos testes
- **CI no GitHub Actions**, com lint e testes a cada push
- **Qualidade nos commits:** Conventional Commits validados por commitlint, Commitizen, Husky, secretlint para nenhuma credencial ir parar no repositório, ESLint e Prettier

## Stack

Next.js · Node.js · PostgreSQL · Docker · Jest · GitHub Actions

## Rodando localmente

Precisa de Node.js (versão em `.nvmrc`) e Docker.

```bash
npm install
npm run dev     # sobe o Postgres, roda as migrations e inicia o Next.js
npm test        # sobe os serviços e roda os testes de integração
```

## Endpoints

| Método     | Rota                       | O que faz                            |
| ---------- | -------------------------- | ------------------------------------ |
| GET        | `/api/v1/status`           | Status da aplicação e do banco       |
| GET, POST  | `/api/v1/migrations`       | Lista e roda as migrations pendentes |
| POST       | `/api/v1/users`            | Cria um usuário                      |
| GET, PATCH | `/api/v1/users/[username]` | Busca e edita um usuário             |
| POST       | `/api/v1/sessions`         | Faz login e cria uma sessão          |
