# Convenções de Código

Este arquivo define **como** escrever o código. A estrutura e as regras (o **quê**) estão em
`architecture.md` — quando um assunto já está lá (rotas, skeleton, erros, datas, dinheiro,
acessibilidade, segurança), aqui há só o lembrete prático e o ponteiro, para não duplicar.

## Idioma

- Código em **inglês**: pastas, arquivos, tipos, variáveis, funções, chaves de API, permissões.
- Interface em **português do Brasil**: labels, botões, mensagens, toasts, títulos, validações.
- Comentários em **português simples** (ver "Comentários").

## Simplicidade

O código deve ser entendido por um dev iniciante.

- Nomes completos e descritivos: `customer`, `isDeleting`, `handleSubmit` — nunca `c`, `flag`, `fn`.
- Funções curtas (idealmente até ~30 linhas) que fazem **uma coisa**.
- `if/else` claros em vez de ternários aninhados; no JSX, no máximo um ternário simples.
- Evite abstrações "espertas" (genéricos complexos, HOCs, reduce encadeado). Prefira o óbvio.
- Retorno antecipado (`if (isLoading) return <CustomerListSkeleton />`) para evitar aninhamento.

## Comentários

- **Todo arquivo** começa com um bloco curto: o que é e para que serve.
- **Todo export** (componente, hook, função, tipo importante) tem JSDoc de 1–3 linhas:
  o que faz, o que recebe, o que devolve.
- Comente o **porquê** de qualquer decisão não óbvia, como se explicasse para alguém começando.
- Não comente o óbvio. Não deixe código comentado/morto.

```tsx
/**
 * Cartão de cliente usado na listagem no celular.
 * Só mostra os dados recebidos; as ações são avisadas para quem usa o componente.
 */

interface CustomerCardProps {
  customer: Customer
  /** Chamado quando a pessoa toca em "Editar". */
  onEdit: (customer: Customer) => void
}

/** Mostra nome, e-mail e situação de um cliente em formato de cartão. */
export function CustomerCard({ customer, onEdit }: CustomerCardProps) { ... }
```

## Nomes de arquivos e símbolos

| O quê | Padrão | Exemplo |
|---|---|---|
| Pasta de módulo | kebab-case, plural | `modules/customers`, `modules/loyalty-programs` |
| Componente / página | PascalCase `.tsx` | `CustomerForm.tsx`, `CustomersListPage.tsx` |
| Página | sufixo `Page` | `CustomerEditPage` |
| Hook | camelCase com `use` | `useCustomerList.ts` |
| DTO (formato da API) | `<entidade>.dto.ts` → `XxxDto`, `XxxPayloadDto` | `customer.dto.ts` → `CustomerDto` |
| Model (formato do app) | `<entidade>.model.ts` → `Xxx` | `customer.model.ts` → `Customer` |
| Mapper | `<entidade>Mapper.ts` → `toXxx`, `toXxxPayload`, `toXxxFormValues` | `customerMapper.ts` |
| API do módulo | `<modulo>Api.ts` | `customersApi.ts` |
| Schema Zod | `<entidade>Schema.ts` → `xxxSchema`, `type XxxFormValues` | `customerSchema.ts` |
| Regra pura | `utils/<assunto>.ts` | `utils/loyaltyPoints.ts` |
| Colunas de tabela | `<entidade>Columns.tsx` | `customerColumns.tsx` |
| Definição do módulo | `module.ts` | `export const customersModule: AppModule` |
| Componentes shadcn | kebab-case (padrão da CLI) | `shared/components/ui/alert-dialog.tsx` |
| Tag do RTK Query | PascalCase singular | `'Customer'` |
| Permissão | `<modulo>.<acao>` | `customers.update` |
| Rota | kebab-case, plural | `/customers`, `/customers/new`, `/customers/:id/edit` |
| Ícone (registro) | `<Significado>Icon` | `CustomersIcon`, `DeleteIcon` |

- Um componente exportado por arquivo. Exports **nomeados** (sem `export default`); no `lazy` use
  `lazy: () => import('./pages/X').then(m => ({ Component: m.XPage }))`.
- Imports com alias `@/` para cruzar pastas; relativos só dentro do mesmo módulo.

## Componentes (UI pura)

- Recebem **Models** e **callbacks** por props; emitem eventos (`onSubmit`, `onEdit`, `onDelete`).
- **Não podem**: chamar API/RTK Query, usar `toast`, navegar por regra de negócio, fazer cálculos de
  domínio, conhecer DTOs, ler `env`.
- **Podem**: estado puramente visual (`useState` para abrir/fechar, aba ativa), formatar para exibição
  com helpers de `shared/lib/format.ts`.
- Props tipadas com `interface <Nome>Props`, cada prop com comentário quando não for óbvia.
- Pequenos e focados (~150 linhas no máximo). Repetiu em 2 lugares → vira componente.
- Antes de criar algo genérico, verifique `shared/components` e o shadcn (`npx shadcn@<versão> add <nome>`).

## Páginas (composição)

- Chamam **um hook principal** do módulo e distribuem dados/ações para componentes.
- Sem `try/catch`, sem regras, sem transformação de dados.
- Toda página usa `<PageHeader title description actions />`.
- Estados obrigatórios: carregando (**skeleton** no formato do conteúdo — ver "Estados de carregamento" em `architecture.md`), recarregando (dados com opacidade), vazio (`EmptyState`),
  erro (mensagem + "Tentar novamente" → `retry` do hook).

```tsx
/** Página de listagem de clientes: junta o hook com os componentes da tela. */
export function CustomersListPage() {
  const list = useCustomerList()

  if (list.hasError) return <ErrorState onRetry={list.retry} />

  return (
    <>
      <PageHeader title="Clientes" actions={<NewCustomerButton />} />
      <CustomerList customers={list.customers} isLoading={list.isLoading} onEdit={list.goToEdit} onDelete={list.askDelete} />
    </>
  )
}
```

## Hooks (regras de negócio)

- Ficam em `modules/<modulo>/hooks/`. Um hook principal por tela (`useCustomerList`, `useCustomerForm`)
  e hooks menores por ação quando ajudar (`useDeleteCustomer`).
- São os únicos que: usam hooks do RTK Query, chamam `.unwrap()`, tratam erro, mostram `toast`,
  navegam após ações, aplicam regras.
- Retornam objeto com nomes claros: **dados** (`customers`), **estados** (`isLoading`, `isEmpty`,
  `hasError`, `isSaving`) e **ações** (`save`, `retry`, `askDelete`, `confirmDelete`).
- Nunca retornam JSX. Nunca expõem DTOs e nunca escrevem nomes de campo da API (isso é papel do mapper).
- Ações devolvidas pelo hook são estáveis: `useCallback` nas funções e constantes fixas para valores vazios (`const noItems: X[] = []`), para não recriar colunas, listas e componentes à toa.
- Regras puras (cálculos, decisões) ficam em `utils/` como funções sem React, e o hook as chama.
- Hooks genéricos sem domínio vão para `shared/hooks/`.

## Mappers e tipos

- DTO (`*.dto.ts`) espelha a API; Model (`*.model.ts`) é o formato do app.
- Só `api/` e `mappers/` importam DTOs.
- Mapper = funções puras, pequenas, comentadas; tratam `null`, datas (`string` → `Date`),
  dinheiro (centavos → reais), enums e nomes de campos.
- `strict` do TypeScript sempre ligado. Proibido `any` — use `unknown` e refine.
- Respostas paginadas: `PaginatedDto<T>` → `toPaginated(dto, toXxx)` → `Paginated<T>`.

## RTK Query

- Um `baseApi` (`shared/api/baseApi.ts`) com `endpoints: () => ({})` e `tagTypes` declarados.
  Ao criar módulo, **adicione a tag nova em `tagTypes`**.
- Cada módulo injeta endpoints com `baseApi.injectEndpoints` e aplica mappers:
  `transformResponse` na entrada e `toXxxPayload` no `body` na saída.
- Nomes: `listX`, `getX`, `createX`, `updateX`, `deleteX`.
- Tags: lista `{ type: 'X', id: 'LIST' }`; item `{ type: 'X', id }`.
  Create invalida LIST; update invalida item + LIST; delete invalida item + LIST.

## Formulários (React Hook Form + Zod)

- Schema em `schemas/<entidade>Schema.ts`; tipo com `z.infer<typeof schema>`.
- Mensagens de validação em português, no schema: `z.string().min(1, 'Informe o nome')`.
- A lógica do formulário (useForm, submit, erros da API, toast, navegação) fica no hook
  `useXxxForm`; o componente `XxxForm` recebe `form` e `onSubmit` prontos.
- Campos com wrappers de `shared/components/form/` (`FormInput`, `FormSelect`, `FormTextarea`),
  que usam `Controller` + `Field`, `FieldLabel`, `FieldError` do shadcn/ui.
- Botão de envio desabilitado e com spinner + "Salvando…" enquanto salva (único lugar onde spinner é permitido).
- **Alterações não salvas**: o hook do formulário usa `useUnsavedChangesGuard(() => form.formState.isDirty && !savedRef.current)`
  (`useBlocker` do React Router + aviso do navegador ao fechar a aba) e a página renderiza
  `<UnsavedChangesDialog {...unsavedChanges} />`. Antes de navegar após salvar com sucesso,
  marque `savedRef.current = true` para não bloquear a própria saída.
- Dinheiro com `FormMoneyInput` (trabalha em centavos); datas só-data com `FormDateInput`
  (devolve `YYYY-MM-DD`, sem fuso).
- Erros 422: o hook chama `getApiFieldErrors(error)` → mapper `toXxxFieldErrors(...)` → `applyFieldErrors(form.setError, ...)`; se nenhum campo receber erro, mostra `toast.error`. O hook nunca escreve nomes de campo da API.

## Rotas, erros, datas, dinheiro e acessibilidade (lembretes)

Detalhes em `architecture.md` (seções Rotas, Tratamento de erros, Datas e dinheiro, Acessibilidade).

- Página nova = rota `lazy` com `handle: { title, breadcrumb, permission }`; nunca repetir layout nem fazer guard dentro da página.
- Links internos com `<Link>`/`<NavLink>`; `useNavigate()` só em hooks.
- Datas: `parseDateTime`/`parseDateOnly` no mapper, `formatDate`/`formatDateTime` na tela. Nunca `new Date("AAAA-MM-DD")`.
- Dinheiro: inteiros em centavos; `formatMoney(cents)` só para exibir.
- Botão só com ícone → `aria-label`; todo campo com label; não informar só por cor; nunca remover o foco visível.

## Mobile first

- Classes base para o **celular**; `sm:`/`md:`/`lg:` adicionam comportamento para telas maiores.
  Nunca use `max-sm:`/`max-md:` para "consertar" o mobile.
- Mínimo 360 px de largura; alvos de toque ≥ 44 px.
- Listagens: `CustomerCard` no celular, tabela a partir de `md:`.
- Grids começam em `grid-cols-1`. Botões principais `w-full sm:w-auto`.
- Texto e espaçamentos com a escala do Tailwind; nada de larguras fixas em px que quebrem no celular.

## Tema

- Só classes semânticas do tema: `bg-primary`, `text-primary-foreground`, `bg-card`,
  `text-muted-foreground`, `border-border`, `bg-destructive`, `text-success`, `rounded-md`, `font-heading`.
- Proibido: `bg-blue-500`, `text-[#333]`, `style={{ color: ... }}`, `font-['Inter']`.
- Cor nova necessária? Crie o **token** em `shared/theme/theme.css` (claro e escuro) e use a classe.
- Ícones: sempre de `@/shared/theme/icons` (nomes semânticos). Proibido importar de `lucide-react`
  fora de `shared/theme/icons.ts` e `shared/components/ui/` (gerados pelo shadcn).
- Gráficos usam `var(--chart-1..5)` via `ChartConfig`.

## Tabelas (TanStack Table v8 + DataTable)

- `<DataTable>` de `shared/components/data-table` com paginação, ordenação e busca **no servidor**
  (`manualPagination`, `manualSorting`) e `renderMobileItem` para cards no celular.
- Parâmetros na URL via `useTableParams()` (page, perPage, search, sort, order).
- Colunas em `components/<entidade>Columns.tsx`, recebendo callbacks; ações respeitam permissões.
- Busca com debounce de 300 ms (`useDebounce`).

## Feedback ao usuário (sempre disparado pelos hooks)

- Sucesso: `toast.success('Cliente criado com sucesso')`.
- Erro: `toast.error(getErrorMessage(error))` (`shared/lib/errors.ts`).
- Ações destrutivas com `<ConfirmDialog>` antes de executar.
- Datas e moeda com `shared/lib/format.ts` (`Intl`, `pt-BR`, `BRL`).

## Permissões

- Constantes em `modules/x/permissions.ts`: `export const customerPermissions = { view: 'customers.view', ... } as const`.
- Rotas com `handle.permission`; botões com `<Can permission>`; regras de permissão compostas ficam em hooks.

## Segurança no dia a dia

- Nunca ler `import.meta.env` fora de `shared/config/env.ts`.
- Auth só é lida/gravada por `shared/session/authStorage.ts`. Nenhum outro arquivo acessa `localStorage` para tokens/usuário, e nunca se salva senha ou dado pessoal sensível.
- Nunca usar `dangerouslySetInnerHTML` sem sanitização; links externos com `rel="noopener noreferrer"`.
- Sem `console.log` com dados de usuário ou tokens.

## Lint e formatação

- `npm run format` (Prettier) e `npm run verify` (lint + `check:architecture` + build) antes de concluir qualquer tarefa e antes de todo push.
- O `verify` é o mesmo comando que a Vercel roda no deploy: se falhar localmente, o deploy também falharia.
