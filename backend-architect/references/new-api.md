# Receita: nova API

Como criar uma API nova a partir do template de referência. O template é
`ramersonrodrigues/adonis-api-template` (público, marcado como template no GitHub); a tag usada
deve ser a da **versão atual do padrão** (topo de `architecture.md`).

> **Ações externas (GitHub, Neon, DNS, VPS) exigem confirmação explícita do usuário, uma a uma.**

## 0. Perguntas antes de começar

1. Nome da API / do repositório (convenção: `<nome>-api`, ex.: `fidelidade-api`).
2. Recursos iniciais além de `auth` — e o que fazer com o exemplo `customers`
   (manter como está / adaptar para um recurso real / remover).
3. O frontend correspondente já existe? Se sim, ele será apontado para esta API no final?

## 1. Cópia e personalização

```bash
git clone --depth 1 --branch v<versão> https://github.com/ramersonrodrigues/adonis-api-template.git <nome>-api
cd <nome>-api && rm -rf .git && git init -b main
```

Personalize:

1. `package.json`: `name` = `<nome>-api`.
2. `.env` de dev: copie de `.env.example`; gere `APP_KEY` (`node ace generate:key`) e `JWT_SECRET`
   (uuid/hex aleatório longo) — cada API tem os seus.
3. `docker-compose.yml` e workflow do CI: nome do serviço/imagem (`ghcr.io/ramersonrodrigues/<nome>-api`)
   e o subdomínio `api-<nome>.<domínio-base>` (o domínio base está no registro privado do usuário).
4. Se `customers` for removido: apague model/migration/repository/service/validators/controller/
   rotas/testes/permissões do recurso e o seed correspondente — o loop de verificação confirma que
   nada quebrou. Se for adaptado, vira o primeiro recurso real (siga `resource-recipe.md` no modo edição).

## 2. Banco no Neon (ação externa — confirmação)

Use o **MCP do Neon** com o projeto compartilhado do registro privado do usuário:

1. Na branch `production`: `CREATE DATABASE <nome_do_app>` (snake_case).
2. Rode as migrations e seeds contra esse database em produção **só no primeiro deploy** —
   em dev, use a branch `dev` (o Neon copia os databases para ela; se ela for antiga, reccrie/resete
   a branch dev a partir de production antes).
3. Configure `.env` de dev apontando para a branch dev (`DATABASE_URL` com SSL).

## 3. Verificação (loop-engineering.md)

1. Seu ciclo: `npm install` → migrations na branch dev → `npm run verify` verde
   (lint + typecheck + testes + build).
2. Verificador subagente: probes HTTP completos (auth + customers ou os recursos que restaram).
3. Só depois do loop com `sucesso` siga para infraestrutura.

## 4. GitHub (ação externa — confirmação)

1. Crie o repositório **público** `ramersonrodrigues/<nome>-api` (MCP GitHub).
2. Commit inicial + push da `main`.
3. Configure os **secrets do repositório** para o CI (ver `infra-deploy.md` §4):
   `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY` e os envs de produção da API.
4. O GHCR publica `ghcr.io/ramersonrodrigues/<nome>-api` — deixe o pacote **público** ou configure
   o pull secret na VPS (ver infra-deploy).

## 5. DNS e primeiro deploy (ação externa — confirmação)

Siga `infra-deploy.md` §5: registro DNS `api-<nome>` → IP da VPS, push na main dispara o CI,
confirme `https://api-<nome>.<domínio>/health` respondendo e o certificado HTTPS válido.

## 6. Registro e memória

`AGENTS.md` da API nova:

```markdown
## Comandos
- dev: npm run dev · verify: npm run verify · testes: npm test

## Infraestrutura
- Repositório: github.com/ramersonrodrigues/<nome>-api
- Neon: database `<nome_do_app>` no projeto compartilhado (branches production/dev)
- Produção: https://api-<nome>.<domínio> (container na VPS Hostinger)
- backend-standard: <versão>
```

Crie `.devin/decisions.md` com a primeira entrada: como a API nasceu, o que foi mantido/removido
do template, decisões e pendências.

## 7. Ligar o frontend

Se houver frontend correspondente: na Vercel/local, `VITE_API_URL=https://api-<nome>.<domínio>`
— o mock-server deixa de ser necessário para os recursos que a API cobre. Comunique ao usuário que
isso é trabalho do `frontend-architect` (ou do orquestrador, quando existir).

## Apêndice: manutenção do template

O template vive em repositório próprio. Toda mudança de padrão: edite o template, rode o verify e
os probes HTTP completos, commite e crie a tag da nova versão. A tag do template, do
`react-admin-template` e do `devin-skills` sobem juntas quando a mudança atravessa os dois lados
(ex.: contrato). Clone local de trabalho: `D:\projetos\adonis-api-template` (ou onde o usuário
indicar — registre no AGENTS.md privado dele).
