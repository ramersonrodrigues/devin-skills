# Arquitetura do padrão de backend

**Versão do padrão: 1.0.0**

O **quê** do padrão: stack, camadas, autenticação, permissões, banco, Docker, verificação e versões.
O contrato exato dos endpoints está em `api-contract.md`. O processo de trabalho está em
`loop-engineering.md`.

---

## Stack

| Peça | Escolha | Por quê |
|---|---|---|
| Framework | **AdonisJS v7** (Node 24+) | Convenções maduras, TypeScript-first, ecossistema oficial completo |
| ORM | **Lucid** (oficial) | Migrations, models e query builder integrados |
| Validação | **VineJS** (oficial) | Validators na entrada de cada endpoint |
| Banco | **PostgreSQL** no **Neon** | Postgres gerenciado, branches copy-on-write baratas |
| Testes | **Japa** (oficial) + testes funcionais de API | O equivalente backend do "teste no navegador" |
| Auth | **Custom**: JWT (`jose`) + refresh opaco no banco | O contrato do frontend exige rotação e detecção de reuso |
| Hash de senha | **scrypt** (módulo `hash` do AdonisJS) | Padrão do framework, sem dependência nativa extra |
| Container | **Docker** (node:24-alpine, multi-stage) | Deploy na VPS Hostinger |
| CI/CD | **GitHub Actions** → GHCR → SSH na VPS | VPS de 1 vCPU nunca builda |

Gerenciador de pacotes: **npm** com `save-exact=true`. Versões novas só depois de 7 dias publicadas.

## Camadas (obrigatório)

```
request → middleware → controller → service → repository → model (Lucid) → banco
                         ↑                                       ↓
                      validator (VineJS)                      entidades
```

| Camada | Responsabilidade | Nunca |
|---|---|---|
| **Controller** | Só HTTP: extrai input validado, chama o service, monta a resposta | Regra de negócio; falar com model/repository direto |
| **Service** | Regra de negócio inteira: decisões, cálculos, orquestração, transações | Conhecer HTTP (nada de `request`/`response`) |
| **Repository** | Só conversa com o Lucid: queries, paginação, filtros, persistência | Regra de negócio; validação |
| **Model** | Entidade Lucid: colunas, relações, casts | Métodos com regra de negócio |

**Regras de dependência** (fiscalizadas em revisão):
- Controller importa service e validators; **nunca** repository nem model.
- Service importa repositories e outros services; **nunca** nada de HTTP (`HttpContext` não entra em service — recebe dados prontos).
- Repository importa models; **nunca** service nem controller.
- Exceção legítima e única: o middleware de auth lê o token e carrega o usuário — é infraestrutura de HTTP, não regra.

**Por que service obrigatório**: CRUDs simples terão services finos (quase repasse) — é o preço da
consistência. Quando a regra engrossar (ex.: pontos de fidelidade com transação), o lugar certo já
existe e o controller não incha.

## Estrutura de pastas

Convenções do AdonisJS v7, com `services/` e `repositories/` como adições do padrão:

```
app/
├── controllers/        # auth_controller.ts, customers_controller.ts, ...
├── services/           # auth_service.ts, customers_service.ts, ...
├── repositories/       # users_repository.ts, customers_repository.ts, ...
├── models/             # user.ts, customer.ts, refresh_token.ts, ...
├── validators/         # auth_validators.ts, customers_validators.ts, ...
├── middleware/         # auth_middleware.ts, permission_middleware.ts
├── services/permissions.ts   # mapa fixo role → permissões
└── exceptions/         # erros de negócio tipados (ex.: NotFoundError, ConflictError)
database/
├── migrations/
└── seeders/
start/
├── routes.ts           # todas as rotas, agrupadas e com middleware
└── kernel.ts
tests/
└── functional/         # auth/*.spec.ts, customers/*.spec.ts, ...
config/
adonisrc.ts
Dockerfile  docker-compose.yml  .github/workflows/deploy.yml
scripts/verify.mjs (se necessário) — ver "Verificação"
```

## Autenticação

Implementação custom que reproduz **exatamente** o contrato do mock-server (detalhes em
`api-contract.md`):

- **Access token**: JWT assinado (`jose`), validade **15 minutos**, payload mínimo (`sub` = user id).
- **Refresh token**: opaco (uuid criptográfico), guardado **no banco** (tabela `refresh_tokens`)
  com `user_id`, `used` (boolean), `created_at`. Validade longa (30 dias) checada no uso.
- **Rotação**: cada `/auth/refresh` marca o token como usado e entrega um **par novo** de tokens.
- **Detecção de reuso**: se um refresh token **já usado** for apresentado, é sinal de roubo —
  **todos** os refresh tokens do usuário são revogados e a resposta é 401.
- **Logout**: apaga o refresh token informado.
- **Reset de senha**: tabela `password_reset_tokens` (token opaco, expiração de 1h, uso único).
  O e-mail **por ora é só log** no console com o link — em produção o fluxo existe mas "envia" logando.
- Senha com **scrypt** via módulo hash do AdonisJS. Nunca logar senha nem token.

## Permissões

- `users.role`: coluna enum — `admin` | `member` | `viewer`.
- **Mapa fixo em código** (`app/services/permissions.ts`):

```typescript
export const PERMISSIONS = {
  admin: ['*'],
  member: ['customers.list', 'customers.view', 'customers.create', 'customers.update', 'customers.delete'],
  viewer: ['customers.list', 'customers.view'],
} as const
```

- Middleware `permission_middleware` recebe a permissão exigida (ex.: `customers.create`) e
  responde **403** se o role do usuário não a tiver. `admin` com `*` passa em tudo.
- O login entrega `permissions` já resolvidas no objeto `user` (o frontend usa para esconder botões).
- **Toda rota de recurso declara sua permissão** — rotas sem permissão explícita são erro de revisão.
- O mapa de permissões do **backend é a fonte da verdade**; o frontend só consome. Recurso novo =
  entradas novas no mapa + permissões resolvidas no login.

## Banco de dados (Neon)

- **Projeto Neon compartilhado** entre os apps; **um database por app** (`nome_do_app`).
- **Branch `production`** → banco de produção. **Branch `dev`** (copy-on-write, barata) → desenvolvimento.
- Testes funcionais rodam **em transação com rollback** (helper do Lucid/Japa) — nunca gravam nem
  apagam dados. Em desenvolvimento e nos probes do verificador, contra a branch dev; **no CI**,
  contra um Postgres efêmero em service container (isolado, gratuito — ver `infra-deploy.md` §4).
- **Migrations** versionadas em `database/migrations/` — nunca editar migration já aplicada em produção;
  correção = migration nova.
- **Seeds**: usuários de demonstração (`admin@demo.com` etc., mesmos do mock) + dados de exemplo,
  para o frontend funcionar de imediato apontando para a API real.
- Conexão: `DATABASE_URL` por ambiente (dev branch local, production na VPS) — Neon exige SSL.
- **Single-tenant**: um negócio por API. Sem `tenant_id` em lugar nenhum.

## Contrato de API

Ver `api-contract.md` — é a peça mais importante. Resumo do espírito:

- **Idêntico ao mock-server do frontend**: trocar mock por API real = mudar só `VITE_API_URL` no front.
- Mensagens em **pt-BR** (o frontend exibe direto ao usuário).
- snake_case nos recursos; exceções documentadas (auth, meta) existem porque o frontend já as consome assim.
- **Nunca mudar unilateralmente**: contrato só muda dos dois lados juntos (front + back).

## Erros e exceções

- Erros de negócio são **exceções tipadas** (`app/exceptions/`): `NotFoundError` → 404,
  `ConflictError` → 422/409 conforme o caso, `ForbiddenError` → 403. Services lançam; um handler
  global traduz para o formato do contrato (`{ message }` ou `{ message, errors }`).
- Erros de validação do VineJS viram **422** `{ message, errors: { campo: 'mensagem' } }` —
  uma mensagem por campo, como o mock.
- Nunca vazar stack trace ou SQL em produção. Erro inesperado = 500 `{ message: 'Erro interno.' }`
  + log completo no console.

## Segurança

- Segredos **só em variáveis de ambiente** — nunca no código nem no repositório. `.env.example`
  documenta as variáveis sem valores reais.
- **Rate limit** nos endpoints de auth (`@adonisjs/limiter`): login e forgot-password são os alvos.
- **CORS** restrito às origens do frontend (env `CORS_ORIGINS`, lista separada por vírgula).
- Headers de segurança do AdonisJS (shield) ligados.
- Rotas internas não expostas: não existe endpoint que liste usuários com senha/hash; `/health`
  responde só `{ status: 'ok' }` — sem versão, sem dados.
- Queries sempre pelo Lucid/query builder (nunca SQL concatenado).

## E-mail

Por ora, **só log**: o envio de e-mail é uma função `app/services/mailer_service.ts` com um único
método que loga o conteúdo. Quando o usuário escolher um provedor, só essa implementação muda —
nenhum service que a usa é tocado.

## Docker e deploy

Detalhes operacionais em `infra-deploy.md`. Princípios arquiteturais:

- **Dockerfile multi-stage** (node:24-alpine): build → imagem final slim, só produção, usuário não-root.
- `docker-compose.yml` da API tem **só o serviço da API** — banco é Neon, proxy é compartilhado da VPS.
- Endpoint **`GET /health`** existe porque o deploy precisa saber se a API está viva (não é
  observabilidade, é infraestrutura).
- Logs simples no stdout (decisão do usuário) — Docker captura; consulta via `docker logs`.
- Migrações de produção rodam **no deploy** (job/step do CI ou entrypoint controlado), nunca
  automaticamente no boot de cada réplica sem controle.

## Verificação automática

`npm run verify` — a barreira que o CI e o loop exigem:

1. **lint** — ESLint/oxlint zero erros;
2. **typecheck** — `tsc --noEmit` limpo;
3. **testes** — Japa: suites funcionais de auth e de cada recurso, todas verdes;
4. **build** — compilação de produção sem erro.

**Testes funcionais obrigatórios** (o equivalente backend do teste no navegador):

- **Auth**: login ok/errado, refresh com rotação, **reuso revoga tudo**, logout, me, reset de senha.
- **Cada recurso**: listar (paginação, busca, ordenação, meta correto), criar (ok + 422 por campo),
  ver, editar, excluir, permissões (viewer não cria, sem token dá 401).

## Versões do padrão

### 1.0.0 (inicial)
Versão de nascimento: camadas controller → service → repository, auth JWT custom com rotação,
contrato idêntico ao mock, Neon compartilhado, Docker + GHCR + deploy via SSH, testes funcionais
obrigatórios.

## Histórico de decisões

| Decisão | Escolha | Alternativa rejeitada | Motivo |
|---|---|---|---|
| Framework | AdonisJS v7 | v6 | Versão atual (fev/2026), type safety melhorado; projeto novo nasce na versão atual |
| Camadas | Controller → Service → Repository | Controller → Repository | Regra grossa (ex.: fidelidade) incharia o controller; service fino em CRUD é o preço da consistência |
| Auth | JWT custom igual ao mock | Auth nativo de tokens opacos | O frontend já consome rotação + detecção de reuso; simetria mock/API real |
| JSON | snake_case nos recursos | camelCase | Contrato já consumido pelo frontend; Postgres usa snake_case naturalmente |
| Neon | Projeto compartilhado, um database por app | Um projeto por app | Custo; painéis pequenos compartilham compute bem |
| Banco de dev | Branch dev no Neon | Postgres local em Docker | Decisão do usuário: mais próximo da produção |
| Permissões | Coluna role + mapa fixo | RBAC em tabelas | Cobre a maioria dos painéis admin com simplicidade |
| Tenancy | Single-tenant | Multi-tenant | Um negócio por app; multi-tenant seria outro desenho |
| Testes | Funcionais de API obrigatórios | Só unitários / sem testes | Backend não tem navegador; o contrato precisa de prova viva |
| E-mail | Só log por ora | SMTP real | Decisão do usuário; provedor entra depois sem mudar services |
| Observabilidade | Logs simples + `/health` | Logs estruturados/monitoramento | Decisão do usuário; `/health` ficou por ser infraestrutura do deploy |
| Proxy | nginx (nginx-proxy + acme-companion) | Caddy/Traefik | Decisão do usuário; a dupla mantém nginx com automação de vhost e certificado |
| Deploy | CI builda → GHCR → SSH pull+up | Build na VPS | VPS tem 1 vCPU; build nela derrubaria os apps |
| Gatilho | Push na main, só com verify verde | Manual | Fluxo contínuo com segurança — casa com a engenharia de loop |
| Criação de arquivos | Sempre pela CLI `node ace make:*` | Escrever à mão | Arquivos nascem no lugar/formato certo do framework; services e repositories (que o ace não gera) são criados à mão no mesmo espírito |
