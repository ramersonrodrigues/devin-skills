# Receita de recurso (CRUD completo)

Passo a passo para o comando `recurso <nome>`. Use o recurso `customers` do template como **modelo
vivo** — copie a estrutura dele em vez de inventar. Os esqueletos abaixo são orientação; o código
de verdade do `customers` é a referência final.

> Antes de começar: leia `api-contract.md` (formato das respostas) e `conventions.md` (nomes,
> ace CLI). Entidade no singular em inglês (ex.: `product` → tabela `products`, rotas `/products`).

## Checklist de arquivos

| # | Arquivo | Como nasce |
|---|---|---|
| 1 | `database/migrations/xxxx_create_<tabela>_table.ts` | `node ace make:migration` |
| 2 | `app/models/<entidade>.ts` | `node ace make:model <entidade>` |
| 3 | `app/repositories/<entidade>s_repository.ts` | à mão (ace não gera) |
| 4 | `app/services/<entidade>s_service.ts` | à mão (ace não gera) |
| 5 | `app/validators/<entidade>s_validators.ts` | `node ace make:validator` |
| 6 | `app/controllers/<entidade>s_controller.ts` | `node ace make:controller` |
| 7 | rotas em `start/routes.ts` | editar |
| 8 | permissões em `app/services/permissions.ts` | editar o mapa fixo |
| 9 | seed de exemplo em `database/seeders/` | `node ace make:seeder` |
| 10 | testes em `tests/functional/<entidade>s/` | `node ace make:test` |

## 1–2. Migration e model

```bash
node ace make:migration create_<tabela>_table
node ace make:model <entidade>
```

- Tabela: `id` increments, colunas em snake_case, `timestamp('created_at')`/`updated_at` do Lucid.
- Datas só-data: `table.date('birth_date')`. Dinheiro: `table.integer('price_cents')`.
- Model com casts: `isActive` boolean, colunas date/datetime conforme o tipo.

## 3. Repository — só Lucid, com a paginação do contrato

```typescript
import <Entidade> from '#models/<entidade>'

/** Parâmetros de listagem já validados pelo validator. */
type ListParams = {
  page: number
  perPage: number
  search?: string
  sort?: string
  order?: 'asc' | 'desc'
}

export class <Entidade>sRepository {
  /** Colunas que a busca textual cobre. */
  private searchableColumns = ['full_name', 'email']
  /** Colunas que o front pode ordenar — allowlist, nunca passe sort direto. */
  private sortableColumns = ['full_name', 'email', 'created_at']

  async paginate(params: ListParams) {
    const query = <Entidade>.query()

    if (params.search) {
      const term = `%${params.search.replace(/[%_]/g, '')}%`
      query.where((builder) => {
        for (const column of this.searchableColumns) builder.orWhere(column, 'ilike', term)
      })
    }

    const sort = params.sort && this.sortableColumns.includes(params.sort) ? params.sort : 'created_at'
    query.orderBy(sort, params.order === 'desc' ? 'desc' : 'asc')

    // Lucid paginate: meta vem do banco; remapeamos para o formato do contrato (camelCase).
    const result = await query.paginate(params.page, params.perPage)
    const meta = result.getMeta()
    return {
      data: result.all(),
      meta: {
        page: meta.currentPage,
        perPage: meta.perPage,
        total: meta.total,
        totalPages: Math.max(1, meta.lastPage),
      },
    }
  }

  findById(id: number) { /* return <Entidade>.find(id) */ }
  create(data: Partial<Entidade>) { /* return <Entidade>.create(data) */ }
  async update(entity: Entidade, data: Partial<Entidade>) { /* merge + save */ }
  async delete(entity: Entidade) { /* delete */ }
  async emailInUse(email: string, exceptId?: number) { /* query de unicidade */ }
}
```

## 4. Service — regra de negócio, sem HTTP

```typescript
export class <Entidade>sService {
  constructor(private repository: <Entidade>sRepository) {}

  list(params: ListParams) { return this.repository.paginate(params) }

  async create(data: <Entidade>Input) {
    // Validação de ESTADO (unicidade) é aqui — formato já foi validado no validator.
    if (await this.repository.emailInUse(data.email)) {
      throw new ConflictError({ email: 'Já existe um cliente com este e-mail.' })
    }
    return this.repository.create(data)
  }

  async update(id: number, data: Partial<Entidade>Input) {
    const entity = await this.repository.findById(id)
    if (!entity) throw new NotFoundError('Cliente não encontrado.')
    if (data.email && (await this.repository.emailInUse(data.email, id))) {
      throw new ConflictError({ email: 'Já existe um cliente com este e-mail.' })
    }
    return this.repository.update(entity, data)
  }

  async delete(id: number) {
    const entity = await this.repository.findById(id)
    if (!entity) throw new NotFoundError('Cliente não encontrado.')
    await this.repository.delete(entity)
  }
}
```

- `ConflictError` carrega o mapa campo → mensagem e vira 422 `{ message: 'Confira os campos
  destacados.', errors }` no handler global.
- `NotFoundError` vira 404 `{ message }`.

## 5. Validators

```typescript
import vine from '@vinejs/vine'

export const create<Entidade>Validator = vine.compile(
  vine.object({
    fullName: vine.string().trim().minLength(1, { message: 'Informe o nome.' }),
    // ...campos conforme o contrato; mensagens em pt-BR
  })
)

export const list<Entidade>sValidator = vine.compile(
  vine.object({
    page: vine.number().positive().optional(),
    perPage: vine.number().positive().max(100).optional(),
    search: vine.string().trim().optional(),
    sort: vine.string().optional(),
    order: vine.enum(['asc', 'desc']).optional(),
  })
)
```

- Input do front chega com as chaves do contrato; o controller traduz para o formato interno se
  necessário — mas mantenha o mais próximo possível do snake_case do banco para minimizar tradução.
  **Decisão prática**: body de escrita em snake_case (como o mock aceita) — o frontend já envia assim.

## 6. Controller — fino

```typescript
@inject()
export default class <Entidade>sController {
  constructor(private service: <Entidade>sService) {}

  async index({ request, response }: HttpContext) {
    const query = await request.validateUsing(list<Entidade>sValidator)
    return response.ok(await this.service.list(query))
  }

  async store({ request, response }: HttpContext) {
    const data = await request.validateUsing(create<Entidade>Validator)
    return response.created(await this.service.create(data))
  }

  async show({ params, response }: HttpContext) { /* 200 ou 404 via service */ }
  async update({ params, request, response }: HttpContext) { /* 200 */ }
  async destroy({ params, response }: HttpContext) { /* 204: response.noContent() */ }
}
```

## 7. Rotas

```typescript
router
  .group(() => {
    router.get('/', [<Entidade>sController, 'index']).use(middleware.permission('<entidade>s.view'))
    router.post('/', [<Entidade>sController, 'store']).use(middleware.permission('<entidade>s.create'))
    router.get('/:id', [<Entidade>sController, 'show']).use(middleware.permission('<entidade>s.view'))
    router.put('/:id', [<Entidade>sController, 'update']).use(middleware.permission('<entidade>s.update'))
    router.delete('/:id', [<Entidade>sController, 'destroy']).use(middleware.permission('<entidade>s.delete'))
  })
  .prefix('/<entidade>s')
  .use(middleware.auth())
```

## 8. Permissões no mapa fixo

Em `app/services/permissions.ts`: adicione as 5 permissões do recurso nos roles certos
(confirme com o usuário quem pode o quê; padrão comum: member faz tudo do recurso, viewer só
list/view — mas **pergunte** se não estiver claro).

## 9. Seed

Alguns registros de exemplo com datas realistas, para o frontend ter o que mostrar de imediato.
E-mails fictícios óbvios (`@exemplo.com`).

## 10. Testes funcionais — obrigatórios

`tests/functional/<entidade>s/crud.spec.ts`, em transação com rollback, cobrindo no mínimo:

1. **listar**: paginação (`meta` exato: page/perPage/total/totalPages), busca filtra, ordenação
   asc/desc, coluna de ordenação inválida é ignorada sem erro.
2. **criar**: 201 com o objeto no formato do contrato; 422 nos campos certos (vazio, e-mail
   inválido, e-mail duplicado).
3. **ver**: 200 com o objeto; 404 inexistente.
4. **editar**: 200; `created_at` preservado; unicidade respeita a exceção do próprio registro.
5. **excluir**: 204; depois 404 no show.
6. **permissões**: sem token → 401; viewer → 403 em create/update/delete; viewer → 200 em list/show.
7. **datas**: se o recurso tem campo só-data, vai e volta `YYYY-MM-DD` puro.

## 11. Fechamento (loop)

1. `npm run verify` verde no seu ciclo (incluindo os testes novos).
2. Verificador subagente com os probes HTTP de `loop-engineering.md` §5 focados no recurso novo.
3. Entrada em `.devin/decisions.md` e relatório curto com estado terminal.
4. Se o recurso existe no frontend como módulo, **avise o usuário** de que o front pode ser
   apontado para a API real — e que o mock-server correspondente pode ser desligado para esse recurso.
