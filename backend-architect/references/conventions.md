# Convenções de código — backend

O **como** escrever: nomes, comentários, validators, migrations, testes. Para o quê e o porquê,
ver `architecture.md`.

## Criação de arquivos: sempre pela CLI do AdonisJS

**Prefira sempre `node ace make:*`** para criar arquivos do framework — eles já nascem no lugar
certo, com o nome certo e o esqueleto da versão instalada:

```bash
node ace make:controller customers     # app/controllers/customers_controller.ts
node ace make:model customer           # model + opção de migration junta (-m)
node ace make:migration create_customers_table
node ace make:validator createCustomer # app/validators/...
node ace make:middleware permission    # app/middleware/...
node ace make:seeder user              # database/seeders/...
node ace make:test customers/crud --suite=functional
```

- O que o ace **não** gera (services e repositories são do nosso padrão, não do framework) é criado
  à mão — no mesmo espírito de nomeação (`snake_case.ts`).
- Depois de gerar, ajuste o esqueleto ao padrão (camadas, comentários pt-BR, mensagens do contrato).
- Rode `node ace list` em dúvida sobre os comandos disponíveis na versão instalada — não presuma flags.

## Nomes

| Coisa | Convenção | Exemplo |
|---|---|---|
| Arquivos | snake_case do AdonisJS | `customers_controller.ts`, `users_repository.ts` |
| Classes | PascalCase | `CustomersController`, `UsersRepository`, `Customer` |
| Model | PascalCase **singular** | `Customer`, `User`, `RefreshToken` |
| Tabela | snake_case plural | `customers`, `refresh_tokens` |
| Colunas | snake_case | `full_name`, `created_at`, `is_active` |
| Variáveis/funções TS | camelCase | `birthDate` no código vira `birth_date` só no banco/JSON |
| Rotas | kebab-case plural | `/customers`, `/auth/forgot-password` |
| Permissões | `<recurso>.<ação>` | `customers.create` — ações: `list`, `view`, `create`, `update`, `delete` |
| Migration | timestamp + verbo | `1737000000_create_customers_table.ts` |
| Exceções de negócio | PascalCase + Error | `NotFoundError`, `ConflictError` |

## Comentários e simplicidade

- **Código para iniciantes**, como no frontend: comentários em pt-BR explicando o porquê das partes
  não óbvias (rotação de token, rollback de teste, transação). Não comente o óbvio.
- Prefira o caminho simples do framework ao padrão elaborado. Nada de abstração "para o futuro":
  o futuro é o comando `atualizar`.
- Mensagens de erro da API sempre em pt-BR, prontas para o usuário final ler.

## Lucid e migrations

- Toda tabela tem `id` auto-incremento, `created_at` e `updated_at` (timestamps do Lucid).
- Migration nunca é editada depois de aplicada em produção — correção = migration nova.
- Models com casts corretos: `boolean` para `is_active`, `date` para datas só-data.
- **Datas só-data** (`birth_date` e similares): coluna `date`, serializada como `YYYY-MM-DD` puro.
  Nunca passar por `new Date(texto)` sem cuidado de fuso — mesma regra de ouro do frontend.
- Queries sempre pelo query builder/Lucid. Filtros de busca usam `ilike` com `%` escapado.
- Ordenação: **allowlist** de colunas ordenáveis por recurso — nunca passe `sort` direto para a query.

## Validators (VineJS)

- Todo endpoint que recebe body ou query relevante tem validator em `app/validators/`.
- Um arquivo por recurso: `customers_validators.ts` exporta `createCustomerValidator`,
  `updateCustomerValidator` e `listCustomersValidator` (query string).
- Mensagens customizadas em pt-BR espelhando o contrato (ex.: `"Informe o nome."`).
- Erro de validação → 422 `{ message: 'Confira os campos destacados.', errors: { campo: 'primeira mensagem' } }`.
  O VineJS entrega arrays de mensagens por campo; o handler do padrão **pega a primeira** —
  o contrato é uma string por campo.
- Unicidade (ex.: e-mail de customer) é checada no **service** (validator não consulta banco por
  regra do padrão: validação de formato no validator, validação de estado no service).

## Controllers

- Finos: validar input → chamar service → responder. Exemplo de forma:

```typescript
export default class CustomersController {
  constructor(private customersService: CustomersService) {}

  async index({ request, response }: HttpContext) {
    const query = await request.validateUsing(listCustomersValidator)
    const result = await this.customersService.list(query)
    return response.ok(result)
  }
}
```

- Injeção de dependência: use o container do AdonisJS (`@adonisjs/core` — `inject()` ou constructor
  injection conforme a v7). Confira a API real na hora de implementar; não presuma.
- Nunca `try/catch` genérico engolindo erro: as exceções tipadas sobem para o handler global.

## Services

- Recebem dados prontos (objetos tipados), nunca `HttpContext`.
- Lançam exceções de negócio tipadas (`NotFoundError`, `ConflictError`) — o handler global traduz.
- Transações quando mexer em mais de uma tabela (`db.transaction()`).

## Repositories

- Só Lucid: `Customer.query()`, filtros, paginação, `create`, `update`, `delete`.
- A **paginação do contrato** é montada aqui: recebe `page`, `perPage`, `search`, `sort`, `order`
  já validados e devolve `{ data, meta: { page, perPage, total, totalPages } }` — camelCase no meta,
  como manda o contrato. Use um helper compartilhado (ver resource-recipe) em vez de repetir.

## Rotas

- Todas em `start/routes.ts`, agrupadas por recurso, com middleware explícito:

```typescript
router
  .group(() => {
    router.get('/', [CustomersController, 'index']).use(middleware.permission('customers.list'))
    // ...
  })
  .prefix('/customers')
  .use(middleware.auth())
```

- Rotas de auth públicas com rate limit; todo o resto atrás do middleware de auth.

## Testes funcionais

- Japa em `tests/functional/`, um arquivo por suite: `auth/login.spec.ts`, `customers/crud.spec.ts`.
- Cada teste roda **em transação com rollback** — nunca grava de verdade na branch dev.
- Teste bate nos endpoints HTTP reais do app de teste (supertest-like do Japa), não chama service direto:
  o contrato é o que está sendo provado.
- Convenção de asserção: status + formato do body (campos exatos do contrato) + efeito no banco
  quando relevante (rotação de token marca `used`, por exemplo).
- Seeds de teste: crie os dados dentro do próprio teste (factories ou inserts), nunca dependa de
  seed global — cada teste é independente.

## Env e config

- `.env.example` documenta todas as variáveis sem valores reais; `.env` real nunca é commitado.
- Validação de env no boot (o AdonisJS já valida as dele; as do padrão — `DATABASE_URL`,
  `JWT_SECRET`, `CORS_ORIGINS` — têm validação explícita com mensagem clara).
- Nenhum segredo em teste: testes usam valores falsos locais.

## Docker

- `Dockerfile` multi-stage: `deps` → `build` → `production` slim, usuário não-root, `node build/bin/server.js`.
- Sem `node_modules` de dev na imagem final; `.dockerignore` enxuto.
- `docker-compose.yml` local: só a API + envs, para quem quiser rodar containerizado em dev
  (o desenvolvimento normal é `npm run dev` direto na máquina).
