# Receita: gerar um módulo

Exemplo usado: entidade **Customer** → módulo `customers`. Substitua nomes conforme a entidade.
Os esqueletos já mostram o **nível de comentário esperado** — mantenha-o no código gerado.
**Modelo vivo**: `src/modules/customers` no app (vindo do template) é a implementação real e testada
destes esqueletos. Ao gerar um módulo, copie a estrutura de lá e adapte — em caso de dúvida, o código
do template tem prioridade sobre os trechos abaixo.

## 0. Levantar requisitos (perguntar se não estiver claro)

- Entidade (singular/plural, em inglês) e rótulo em português ("Cliente"/"Clientes").
- **Formato da API** (DTO): nomes dos campos como a API envia/recebe. Se o backend ainda não
  existe, use o contrato do `backend-architect` ou `snake_case` como padrão e avise o usuário.
- Campos do app (Model): nome, tipo, obrigatório, validação, aparece na tabela/card? ordenável?
- Regras de negócio da entidade (ex.: "cliente inativo não pode ganhar pontos").
- Operações: listar, criar, editar, excluir, detalhar.
- Permissões e item no menu (título + ícone semântico).

## 1. Arquivos a criar

```
src/modules/customers/
├── index.ts
├── module.ts
├── routes.tsx
├── permissions.ts
├── types/customer.dto.ts
├── types/customer.model.ts
├── mappers/customerMapper.ts
├── api/customersApi.ts
├── schemas/customerSchema.ts
├── utils/                       # só se houver regras puras
├── hooks/useCustomerList.ts
├── hooks/useCustomerForm.ts
├── components/CustomerForm.tsx
├── components/CustomerCard.tsx       # item da lista no celular
├── components/CustomerCardSkeleton.tsx # (se o card tiver formato próprio) skeleton do card
├── components/customerColumns.tsx    # colunas da tabela (md+)
├── pages/CustomersListPage.tsx
├── pages/CustomerCreatePage.tsx
├── pages/CustomerEditPage.tsx
```

## 2. Arquivos a alterar

1. `src/shared/api/baseApi.ts` → adicionar `'Customer'` em `tagTypes`.
2. `src/shared/theme/icons.ts` → exportar o ícone semântico (`Users as CustomersIcon`) se não existir.
3. `src/app/modules.ts` → adicionar `customersModule`.
4. Se o app usa a API simulada (`mock-server/`): adicionar a coleção em `seed.cjs` (dados no formato DTO),
   as validações 422 da entidade em `server.cjs` e rodar `npm run mock:seed`.
5. Avisar o usuário sobre permissões novas que o backend precisa conhecer.

## 3. Esqueletos

### `types/customer.dto.ts`
```ts
/**
 * Formato dos dados de cliente EXATAMENTE como a API envia e recebe.
 * Só as pastas api/ e mappers/ devem usar estes tipos.
 */

/** Cliente como vem da API. */
export interface CustomerDto {
  id: number
  full_name: string
  email: string
  phone_number: string | null
  birth_date: string | null // só data, sem hora: "AAAA-MM-DD"
  is_active: boolean
  created_at: string // data e hora em texto (ISO 8601, com fuso)
}

/** Dados que a API espera receber para criar/editar um cliente. */
export interface CustomerPayloadDto {
  full_name: string
  email: string
  phone_number: string | null
  birth_date: string | null
  is_active: boolean
}
```

### `types/customer.model.ts`
```ts
/**
 * Formato de cliente usado DENTRO do app (telas, hooks e componentes).
 * Pode ser diferente da API: aqui usamos nomes claros e tipos práticos.
 */

/** Situação do cliente no app. */
export type CustomerStatus = 'active' | 'inactive'

/** Cliente pronto para ser usado nas telas. */
export interface Customer {
  id: string
  name: string
  email: string
  phone: string | null
  birthDate: Date | null
  status: CustomerStatus
  createdAt: Date
}
```

### `schemas/customerSchema.ts`
```ts
/**
 * Regras de validação do formulário de cliente.
 * As mensagens aparecem para o usuário, por isso ficam em português.
 */
import { z } from 'zod'

export const customerSchema = z.object({
  name: z.string().trim().min(1, 'Informe o nome'),
  email: z.email('E-mail inválido'),
  phone: z.string().trim(),
  // Data só com dia ("AAAA-MM-DD") ou vazio, quando a pessoa não informar.
  birthDate: z.union([z.iso.date('Data inválida'), z.literal('')]),
  status: z.enum(['active', 'inactive']),
})

/** Valores do formulário de cliente (gerado a partir do schema acima). */
export type CustomerFormValues = z.infer<typeof customerSchema>
```

### `mappers/customerMapper.ts`
```ts
/**
 * Mapper de clientes: traduz os dados entre a API (DTO) e o app (Model).
 * Se a API mudar o nome ou o formato de um campo, só este arquivo precisa mudar.
 */
import { parseDateOnly, parseDateTime, toDateOnlyString } from '@/shared/lib/dates'
import type { FieldErrorsMap } from '@/shared/lib/errors'
import type { CustomerFormValues } from '../schemas/customerSchema'
import type { CustomerDto, CustomerPayloadDto } from '../types/customer.dto'
import type { Customer } from '../types/customer.model'

/** API → app: converte um cliente recebido da API para o formato das telas. */
export function toCustomer(dto: CustomerDto): Customer {
  return {
    id: String(dto.id),
    name: dto.full_name,
    email: dto.email,
    phone: dto.phone_number,
    // Data só com dia: NÃO usar new Date(texto), senão no Brasil ela aparece um dia antes.
    birthDate: dto.birth_date ? parseDateOnly(dto.birth_date) : null,
    status: dto.is_active ? 'active' : 'inactive',
    // Data e hora vêm como texto; transformamos em Date para formatar com facilidade.
    createdAt: parseDateTime(dto.created_at),
  }
}

/** Formulário → API: monta os dados no formato que a API espera receber. */
export function toCustomerPayload(values: CustomerFormValues): CustomerPayloadDto {
  return {
    full_name: values.name,
    email: values.email,
    // Campo vazio no formulário vira null, que é como a API representa "sem telefone".
    phone_number: values.phone === '' ? null : values.phone,
    birth_date: values.birthDate === '' ? null : values.birthDate,
    is_active: values.status === 'active',
  }
}

/** App → formulário: preenche o formulário de edição com um cliente existente. */
export function toCustomerFormValues(customer: Customer): CustomerFormValues {
  return {
    name: customer.name,
    email: customer.email,
    phone: customer.phone ?? '',
    birthDate: customer.birthDate ? toDateOnlyString(customer.birthDate) : '',
    status: customer.status,
  }
}

// Qual campo do formulário corresponde a cada campo da API.
// Usado para mostrar o erro da API embaixo do campo certo na tela.
const formFieldByApiField: Record<string, keyof CustomerFormValues> = {
  full_name: 'name',
  email: 'email',
  phone_number: 'phone',
  birth_date: 'birthDate',
  is_active: 'status',
}

/**
 * Erros da API → erros do formulário.
 * Recebe os erros por campo no formato da API (ex.: { full_name: 'Já existe' })
 * e devolve no formato do formulário (ex.: { name: 'Já existe' }).
 * Campos que o formulário não conhece são ignorados.
 */
export function toCustomerFieldErrors(apiErrors: Record<string, string>): FieldErrorsMap<CustomerFormValues> {
  const formErrors: FieldErrorsMap<CustomerFormValues> = {}
  for (const [apiField, message] of Object.entries(apiErrors)) {
    const formField = formFieldByApiField[apiField]
    if (formField) formErrors[formField] = message
  }
  return formErrors
}
```

### `permissions.ts`
```ts
/** Permissões do módulo de clientes. O backend precisa conhecer os mesmos nomes. */
export const customerPermissions = {
  view: 'customers.view',
  create: 'customers.create',
  update: 'customers.update',
  delete: 'customers.delete',
} as const
```

### `api/customersApi.ts`
```ts
/**
 * Chamadas à API de clientes.
 * Cada resposta passa pelo mapper, então o resto do app só enxerga o formato "Customer".
 */
import { baseApi } from '@/shared/api/baseApi'
import { toPaginated, type PaginatedDto } from '@/shared/api/pagination'
import type { ListParams, Paginated } from '@/shared/types'
import { toCustomer, toCustomerPayload } from '../mappers/customerMapper'
import type { CustomerFormValues } from '../schemas/customerSchema'
import type { CustomerDto } from '../types/customer.dto'
import type { Customer } from '../types/customer.model'

export const customersApi = baseApi.injectEndpoints({
  endpoints: (build) => ({
    /** Lista clientes com paginação, busca e ordenação. */
    listCustomers: build.query<Paginated<Customer>, ListParams>({
      query: (params) => ({ url: '/customers', params }),
      transformResponse: (dto: PaginatedDto<CustomerDto>) => toPaginated(dto, toCustomer),
      // "Tags" dizem ao RTK Query quais dados recarregar depois de criar/editar/excluir.
      providesTags: (result) => [
        { type: 'Customer', id: 'LIST' },
        ...(result?.items.map(({ id }) => ({ type: 'Customer' as const, id })) ?? []),
      ],
    }),
    /** Busca um cliente pelo id. */
    getCustomer: build.query<Customer, string>({
      query: (id) => `/customers/${id}`,
      transformResponse: (dto: CustomerDto) => toCustomer(dto),
      providesTags: (_result, _error, id) => [{ type: 'Customer', id }],
    }),
    /** Cria um cliente. */
    createCustomer: build.mutation<Customer, CustomerFormValues>({
      query: (values) => ({ url: '/customers', method: 'POST', body: toCustomerPayload(values) }),
      transformResponse: (dto: CustomerDto) => toCustomer(dto),
      invalidatesTags: [{ type: 'Customer', id: 'LIST' }],
    }),
    /** Atualiza um cliente. */
    updateCustomer: build.mutation<Customer, { id: string; values: CustomerFormValues }>({
      query: ({ id, values }) => ({ url: `/customers/${id}`, method: 'PUT', body: toCustomerPayload(values) }),
      transformResponse: (dto: CustomerDto) => toCustomer(dto),
      invalidatesTags: (_result, _error, { id }) => [{ type: 'Customer', id }, { type: 'Customer', id: 'LIST' }],
    }),
    /** Exclui um cliente. */
    deleteCustomer: build.mutation<void, string>({
      query: (id) => ({ url: `/customers/${id}`, method: 'DELETE' }),
      invalidatesTags: (_result, _error, id) => [{ type: 'Customer', id }, { type: 'Customer', id: 'LIST' }],
    }),
  }),
})

export const {
  useListCustomersQuery,
  useGetCustomerQuery,
  useCreateCustomerMutation,
  useUpdateCustomerMutation,
  useDeleteCustomerMutation,
} = customersApi
```

### `hooks/useCustomerList.ts`
```ts
/**
 * Regras da tela de listagem de clientes.
 * Busca os dados, controla paginação/busca e cuida da exclusão.
 * A página só usa o que este hook devolve — ela não precisa saber COMO isso funciona.
 */
import { useCallback, useState } from 'react'
import { useNavigate } from 'react-router'
import { toast } from 'sonner'
import { useTableParams } from '@/shared/hooks/useTableParams'
import { getErrorMessage } from '@/shared/lib/errors'
import { useDeleteCustomerMutation, useListCustomersQuery } from '../api/customersApi'
import type { Customer } from '../types/customer.model'

// Lista vazia fixa: evita criar um array novo a cada renderização enquanto os dados não chegam.
const noCustomers: Customer[] = []

/** Entrega tudo que a tela de listagem de clientes precisa. */
export function useCustomerList() {
  const navigate = useNavigate()
  const table = useTableParams({ sort: 'name' })
  const query = useListCustomersQuery(table.params)
  const [deleteCustomerRequest, deleteState] = useDeleteCustomerMutation()

  // Cliente escolhido para excluir. Enquanto for null, o diálogo de confirmação fica fechado.
  const [customerToDelete, setCustomerToDelete] = useState<Customer | null>(null)

  // As ações usam useCallback para continuarem sendo "a mesma função" entre renderizações.
  // Assim, componentes e listas que as recebem (ex.: colunas da tabela) não são recriados à toa.
  const goToCreate = useCallback(() => navigate('/customers/new'), [navigate])
  const goToEdit = useCallback((customer: Customer) => navigate(`/customers/${customer.id}/edit`), [navigate])
  const cancelDelete = useCallback(() => setCustomerToDelete(null), [])

  /** Exclui o cliente escolhido e avisa o resultado. */
  const confirmDelete = useCallback(async () => {
    if (!customerToDelete) return
    try {
      await deleteCustomerRequest(customerToDelete.id).unwrap()
      toast.success('Cliente excluído com sucesso')
    } catch (error) {
      toast.error(getErrorMessage(error))
    } finally {
      setCustomerToDelete(null)
    }
  }, [customerToDelete, deleteCustomerRequest])

  return {
    // dados
    customers: query.data?.items ?? noCustomers,
    pageCount: query.data?.totalPages ?? 0,
    customerToDelete,
    // estados
    // isLoading: primeira carga (mostra skeleton). isRefreshing: recarga com dados já na tela (mantém os dados).
    isLoading: query.isLoading,
    isRefreshing: query.isFetching && !query.isLoading,
    isEmpty: !query.isFetching && query.data?.items.length === 0,
    hasError: query.isError,
    isDeleting: deleteState.isLoading,
    // tabela (paginação, busca, ordenação ligadas à URL)
    table,
    // ações
    retry: query.refetch,
    goToCreate,
    goToEdit,
    askDelete: setCustomerToDelete, // funções "set" do useState já são estáveis
    cancelDelete,
    confirmDelete,
  }
}
```

### `hooks/useCustomerForm.ts`
```ts
/**
 * Regras do formulário de cliente (criar e editar).
 * Monta o formulário, carrega o cliente na edição, salva e trata erros.
 */
import { zodResolver } from '@hookform/resolvers/zod'
import { useEffect, useRef } from 'react'
import { useForm } from 'react-hook-form'
import { useNavigate } from 'react-router'
import { toast } from 'sonner'
import { useUnsavedChangesGuard } from '@/shared/hooks/useUnsavedChangesGuard'
import { applyFieldErrors, getApiFieldErrors, getErrorMessage } from '@/shared/lib/errors'
import { useCreateCustomerMutation, useGetCustomerQuery, useUpdateCustomerMutation } from '../api/customersApi'
import { toCustomerFieldErrors, toCustomerFormValues } from '../mappers/customerMapper'
import { customerSchema, type CustomerFormValues } from '../schemas/customerSchema'

const emptyValues: CustomerFormValues = { name: '', email: '', phone: '', birthDate: '', status: 'active' }

/**
 * @param customerId id do cliente para editar; sem id, o formulário cria um cliente novo.
 */
export function useCustomerForm(customerId?: string) {
  const navigate = useNavigate()
  const isEditing = Boolean(customerId)

  // Na criação não há o que buscar, então pulamos a requisição ("skip").
  const customerQuery = useGetCustomerQuery(customerId ?? '', { skip: !isEditing })
  const [createCustomer] = useCreateCustomerMutation()
  const [updateCustomer] = useUpdateCustomerMutation()

  const form = useForm<CustomerFormValues>({ resolver: zodResolver(customerSchema), defaultValues: emptyValues })

  // Marca que salvamos com sucesso, para o aviso de "alterações não salvas" não bloquear a saída.
  const savedRef = useRef(false)
  // Se a pessoa tentar sair com o formulário alterado e não salvo, perguntamos antes.
  const unsavedChanges = useUnsavedChangesGuard(() => form.formState.isDirty && !savedRef.current)

  // Quando o cliente chega da API, preenchemos o formulário com os dados dele.
  useEffect(() => {
    if (customerQuery.data) form.reset(toCustomerFormValues(customerQuery.data))
  }, [customerQuery.data, form])

  /** Salva o cliente (cria ou atualiza) e volta para a lista. */
  async function save(values: CustomerFormValues) {
    try {
      if (customerId) {
        await updateCustomer({ id: customerId, values }).unwrap()
        toast.success('Cliente atualizado com sucesso')
      } else {
        await createCustomer(values).unwrap()
        toast.success('Cliente criado com sucesso')
      }
      savedRef.current = true
      navigate('/customers')
    } catch (error) {
      // Se a API apontar erro em algum campo (ex.: e-mail já usado), mostramos embaixo do campo.
      // O mapper traduz os nomes de campo da API para os do formulário — o hook não conhece a API.
      const apiFieldErrors = getApiFieldErrors(error)
      const showedOnFields = apiFieldErrors !== null && applyFieldErrors(form.setError, toCustomerFieldErrors(apiFieldErrors))
      // Se não deu para mostrar em nenhum campo, avisamos com uma mensagem geral.
      if (!showedOnFields) toast.error(getErrorMessage(error))
    }
  }

  return {
    form,
    isEditing,
    isLoading: customerQuery.isLoading,
    hasError: customerQuery.isError,
    isSaving: form.formState.isSubmitting,
    unsavedChanges, // { isOpen, stay, leave } para o UnsavedChangesDialog
    submit: form.handleSubmit(save),
    cancel: () => navigate('/customers'),
  }
}
```

### `components/CustomerForm.tsx` (UI pura)
```tsx
/**
 * Formulário de cliente. Só desenha os campos:
 * quem usa este componente decide o que acontece ao salvar (ver useCustomerForm).
 */
import type { UseFormReturn } from 'react-hook-form'
import { FormDateInput, FormInput, FormSelect } from '@/shared/components/form'
import { Button } from '@/shared/components/ui/button'
import { FieldGroup } from '@/shared/components/ui/field'
import type { CustomerFormValues } from '../schemas/customerSchema'

interface CustomerFormProps {
  form: UseFormReturn<CustomerFormValues>
  onSubmit: () => void
  onCancel: () => void
  isSaving: boolean
  submitLabel: string
}

/** Campos do cliente em uma coluna no celular e duas colunas em telas maiores. */
export function CustomerForm({ form, onSubmit, onCancel, isSaving, submitLabel }: CustomerFormProps) {
  return (
    <form onSubmit={onSubmit} className="space-y-6">
      <FieldGroup className="grid grid-cols-1 gap-4 md:grid-cols-2">
        <FormInput control={form.control} name="name" label="Nome" />
        <FormInput control={form.control} name="email" label="E-mail" type="email" />
        <FormInput control={form.control} name="phone" label="Telefone" inputMode="tel" />
        <FormDateInput control={form.control} name="birthDate" label="Data de nascimento" />
        <FormSelect
          control={form.control}
          name="status"
          label="Situação"
          options={[
            { value: 'active', label: 'Ativo' },
            { value: 'inactive', label: 'Inativo' },
          ]}
        />
      </FieldGroup>

      {/* No celular os botões ocupam a largura toda; em telas maiores ficam lado a lado. */}
      <div className="flex flex-col-reverse gap-2 sm:flex-row sm:justify-end">
        <Button type="button" variant="outline" className="w-full sm:w-auto" onClick={onCancel}>
          Cancelar
        </Button>
        <Button type="submit" className="w-full sm:w-auto" disabled={isSaving}>
          {submitLabel}
        </Button>
      </div>
    </form>
  )
}
```

### `components/CustomerCard.tsx` (lista no celular)
- Recebe `customer`, `onEdit`, `onDelete`. Mostra nome, e-mail, `Badge` de situação e menu de ações.
- Usa `Card` do shadcn, ícones de `@/shared/theme/icons` e `<Can>` para as ações.

### `components/customerColumns.tsx` (tabela em `md+`)
- `getCustomerColumns({ onEdit, onDelete }): ColumnDef<Customer>[]`.
- Cabeçalhos ordenáveis com `DataTableColumnHeader`; datas com `formatDate`; coluna de ações com
  `DataTableRowActions` + permissões.

### `pages/CustomersListPage.tsx` (composição)
```tsx
/**
 * Página de listagem de clientes.
 * Junta o hook (regras) com os componentes (visual). Não tem lógica própria.
 */
export function CustomersListPage() {
  const list = useCustomerList()
  const columns = useMemo(
    () => getCustomerColumns({ onEdit: list.goToEdit, onDelete: list.askDelete }),
    [list.goToEdit, list.askDelete],
  )

  return (
    <>
      <PageHeader
        title="Clientes"
        description="Gerencie os clientes cadastrados"
        actions={
          <Can permission={customerPermissions.create}>
            <Button className="w-full sm:w-auto" onClick={list.goToCreate}>
              <AddIcon /> Novo cliente
            </Button>
          </Can>
        }
      />

      <DataTable
        columns={columns}
        data={list.customers}
        pageCount={list.pageCount}
        isLoading={list.isLoading}       // primeira carga → skeleton (tabela no desktop, cards no celular)
        isRefreshing={list.isRefreshing} // recarga → mantém os dados com opacidade
        isEmpty={list.isEmpty}
        hasError={list.hasError}
        onRetry={list.retry}
        searchPlaceholder="Buscar por nome ou e-mail"
        {...list.table.state}
        {...list.table.handlers}
        // No celular, cada linha vira um cartão.
        renderMobileItem={(customer) => (
          <CustomerCard customer={customer} onEdit={list.goToEdit} onDelete={list.askDelete} />
        )}
      />

      <ConfirmDialog
        open={list.customerToDelete !== null}
        onCancel={list.cancelDelete}
        onConfirm={list.confirmDelete}
        isLoading={list.isDeleting}
        title="Excluir cliente?"
        description={`"${list.customerToDelete?.name}" será excluído permanentemente.`}
        confirmLabel="Excluir"
        destructive
      />
    </>
  )
}
```

### `pages/CustomerCreatePage.tsx` / `CustomerEditPage.tsx`
- Create: `const customerForm = useCustomerForm()` → `PageHeader` + `<CustomerForm form onSubmit={customerForm.submit} ... submitLabel="Salvar" />`
  + `<UnsavedChangesDialog {...customerForm.unsavedChanges} />`.
- Edit: `const { id } = useParams()` → `useCustomerForm(id)`; `isLoading` → `<FormSkeleton fields={5} />`;
  `hasError` → `ErrorState`; senão o mesmo `CustomerForm` com `submitLabel="Salvar alterações"` + `UnsavedChangesDialog`.

### `routes.tsx`
```tsx
/** Rotas do módulo de clientes. Cada página é carregada só quando a pessoa entra nela (lazy). */
import type { RouteObject } from 'react-router'
import { customerPermissions } from './permissions'

export const customerRoutes: RouteObject[] = [
  {
    path: 'customers',
    handle: { title: 'Clientes', breadcrumb: 'Clientes', permission: customerPermissions.view },
    children: [
      { index: true, lazy: () => import('./pages/CustomersListPage').then((m) => ({ Component: m.CustomersListPage })) },
      {
        path: 'new',
        handle: { title: 'Novo cliente', breadcrumb: 'Novo', permission: customerPermissions.create },
        lazy: () => import('./pages/CustomerCreatePage').then((m) => ({ Component: m.CustomerCreatePage })),
      },
      {
        path: ':id/edit',
        handle: { title: 'Editar cliente', breadcrumb: 'Editar', permission: customerPermissions.update },
        lazy: () => import('./pages/CustomerEditPage').then((m) => ({ Component: m.CustomerEditPage })),
      },
    ],
  },
]
```

### `module.ts`
```ts
/** Definição do módulo de clientes: suas rotas e o item que aparece no menu lateral. */
import { CustomersIcon } from '@/shared/theme/icons'
import type { AppModule } from '@/shared/types'
import { customerPermissions } from './permissions'
import { customerRoutes } from './routes'

export const customersModule: AppModule = {
  id: 'customers',
  routes: customerRoutes,
  nav: [{ title: 'Clientes', to: '/customers', icon: CustomersIcon, permission: customerPermissions.view }],
}
```

### `index.ts`
```ts
/** O que o módulo de clientes oferece para o resto do app. Outros módulos só importam daqui. */
export { customersModule } from './module'
export { customerPermissions } from './permissions'
export type { Customer } from './types/customer.model'
```

### API simulada (`mock-server/`), se o app ainda não tem backend
- `seed.cjs`: coleção `customers` com ~25 registros **no formato DTO** (`full_name`, `is_active`, `birth_date`…).
- `server.cjs`: validações da entidade (obrigatórios, e-mail duplicado → 422 `{ message, errors: { email: "…" } }`).
- Paginação, busca, ordenação, CRUD, autenticação e atraso já são feitos pelo servidor — não reimplementar.
- O front **não muda** para usar a API simulada ou a real: só o `VITE_API_URL`.

## 4. Verificação (loop: você, depois o verificador subagente)

**Seu ciclo (criador):**

1. `npm run verify` sem erros (lint + arquitetura + build), dentro do orçamento de `loop-engineering.md`.
2. Conferir regras: nenhum componente importa `api/`, `toast` ou DTO; nenhuma cor/ícone fora do tema.

**Depois o verificador subagente** (contexto limpo, nunca corrige — ver `loop-engineering.md` §2 e §5),
com o app rodando e o Chrome DevTools MCP, em **360×740** e **1440×900**:

1. Listar (cards no celular, tabela no desktop), paginar, ordenar, buscar, criar, editar, excluir;
   console sem erros; requisições e payloads (formato DTO) corretos na aba Network.
2. Menu, breadcrumbs, título da aba e modo escuro.
3. Com rede lenta emulada (`emulate` → `Slow 4G`): skeleton na primeira carga (cards no celular,
   tabela no desktop) e, ao paginar/buscar, os dados continuam na tela com opacidade.
4. Alterar o formulário e tentar sair → aviso de alterações não salvas; salvar → sai sem aviso.
5. Acessar `/<modulo>/qualquer-coisa/inexistente` → 404 dentro do layout.
6. Permissões: com um usuário sem permissão, botões de ação somem e a rota proibida mostra "Acesso negado".
7. Erro 422 do servidor aparece no campo correto do formulário (ex.: e-mail duplicado).

Corrigiu o que o verificador apontou? Ele confere de novo. Ao final, registre a entrada em
`.devin/decisions.md` do app e feche com o relatório curto (estado + resumo).
