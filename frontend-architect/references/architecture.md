# Arquitetura de Frontend — Padrão

Tipo de app alvo: **painéis administrativos / dashboards** (SPA autenticada).

**Versão do padrão: 1.0.0** — ver seção "Versões do padrão" no final. Todo app registra no seu
`AGENTS.md` a versão que segue (`frontend-standard: 1.0.0`).

> **Fonte da verdade**: este arquivo define **o quê** (estrutura e regras) e `conventions.md`
> define **como** escrever o código. O resumo do `SKILL.md` é só orientação: em caso de conflito,
> valem estes arquivos.

## Stack

| Camada | Escolha | Observações |
|---|---|---|
| Build | **Vite** + **React** + **TypeScript** | Template `react-ts` do `create-vite`. Lint com **oxlint** (padrão do template). |
| Pacotes | **npm** | Versões com ≥ 7 dias de publicação (`npm_config_before`). |
| UI | **Tailwind CSS v4** + **shadcn/ui** (base `radix`, preset `nova`) | Ícones **lucide-react**. Toasts **sonner**. Tema claro/escuro com **next-themes**. |
| Estado global | **Redux Toolkit** | Só para estado realmente global (sessão, preferências). |
| Dados do servidor | **RTK Query** com `fetchBaseQuery` | Sem Axios. Cache, loading, erro e invalidação por tags. |
| Rotas | **React Router** (`createBrowserRouter`) | Layouts aninhados, 404, `errorElement`, `lazy`, fallback de carregamento, `handle` (título, breadcrumb, permissão). Ver "Rotas". |
| Formulários | **React Hook Form** + **Zod** (`@hookform/resolvers/zod`) | Componentes `Field*` do shadcn/ui + `Controller`. |
| Tabelas | **TanStack Table v8** (`@tanstack/react-table@^8`) | Fixar na v8 — a v9 mudou a API e não é compatível com o padrão Data Table do shadcn. |
| Gráficos | **Recharts** via `chart` do shadcn/ui | |
| API simulada (dev) | **json-server 0.17.4** em `mock-server/` | Só enquanto o backend não existe. Fica fora do `src/` e segue o mesmo contrato da API real — trocar = mudar `VITE_API_URL`. Ver "API simulada". |
| Formatação | **Prettier** + `prettier-plugin-tailwindcss` | |
| Testes | **Nenhum por enquanto** | Decisão do usuário. Verificação = lint + build + navegador. |
| Deploy | **Vercel** | SPA com rewrite de todas as rotas para `index.html`. |

## Estrutura de pastas

```
src/
├── main.tsx                 # renderiza <App />
├── index.css                # importa Tailwind + shared/theme/theme.css (nada de cor aqui)
├── app/                     # COMPOSIÇÃO — junta tudo, não tem regra de negócio
│   ├── App.tsx              # <Providers> + <RouterProvider>
│   ├── providers.tsx        # Redux, ThemeProvider, TooltipProvider, Toaster
│   ├── store.ts             # configureStore (baseApi + session + reducers declarados pelos módulos)
│   ├── hooks.ts             # useAppDispatch / useAppSelector tipados
│   ├── router.tsx           # árvore de rotas: layouts, guards, módulos, 404, errorElement
│   ├── modules.ts           # REGISTRO ÚNICO de módulos (rotas + menu)
│   ├── layout/              # RootLayout, AuthLayout, AdminLayout, AppSidebar, AppHeader, NavigationProgress
│   └── pages/               # NotFoundPage (404), RouteErrorPage (erros), AppSplash (primeira carga)
├── modules/                 # FUNCIONALIDADES — um módulo por área do sistema
│   ├── auth/                # ENTRAR/SAIR: login, esqueci/redefinir senha, logout, guards, "Acesso negado"
│   ├── dashboard/           # página inicial com indicadores e gráficos
│   ├── account/             # MINHA CONTA: perfil, alterar senha, preferências (tema)
│   ├── customers/           # exemplo de CRUD completo (referência do comando `modulo`)
│   └── <modulo>/            # ver "Anatomia de um módulo"
├── shared/                  # REUTILIZÁVEL — não conhece nenhum módulo
│   ├── theme/               # TEMA: theme.css (tokens de cor/fonte/raio/sombra), icons.ts (registro de ícones), README do tema
│   ├── api/                 # baseApi, baseQueryWithReauth, DTO/mapper de paginação
│   ├── session/             # authStorage (localStorage), sessionSlice, persistência, sync entre abas, useHasPermission, <Can>
│   ├── components/
│   │   ├── ui/              # componentes do shadcn/ui (gerados pela CLI)
│   │   ├── form/            # FormInput, FormSelect, FormTextarea (RHF + Field)
│   │   ├── data-table/      # DataTable, DataTablePagination, DataTableColumnHeader
│   │   ├── skeletons/       # PageSkeleton, TableSkeleton, CardListSkeleton, FormSkeleton, StatCardsSkeleton, ChartSkeleton
│   │   └── ...              # PageHeader, ConfirmDialog, UnsavedChangesDialog, EmptyState, ErrorState
│   ├── hooks/               # useTableParams, useDebounce, useUnsavedChangesGuard, use-mobile, ...
│   ├── lib/                 # utils (cn), errors, dates (datas), money (dinheiro em centavos), format
│   ├── config/              # env.ts (envs validadas com Zod) e app.ts (appId, nome do app)
│   └── types/               # AppModule, NavItem, Paginated<T>, ListParams
```

### Anatomia de um módulo

```
modules/customers/
├── index.ts                 # API pública: export { customersModule } e o que outros módulos podem usar
├── module.ts                # definição AppModule: id, rotas, itens de menu
├── routes.tsx               # RouteObject[] do módulo (páginas com lazy)
├── permissions.ts           # constantes de permissão do módulo
├── types/
│   ├── customer.dto.ts      # formato EXATO da API (DTO) — só api/ e mappers/ conhecem
│   └── customer.model.ts    # formato usado pelo APP (Model) — o resto do módulo usa este
├── mappers/customerMapper.ts# converte DTO ⇄ Model (toCustomer, toCustomerPayload)
├── api/customersApi.ts      # baseApi.injectEndpoints; usa o mapper em transformResponse/query
├── hooks/                   # REGRAS DE NEGÓCIO e orquestração: useCustomerList, useCustomerForm, useDeleteCustomer
├── utils/                   # (opcional) funções puras de regra de negócio (cálculos, validações extras)
├── schemas/customerSchema.ts# schema Zod do formulário (+ tipo via z.infer)
├── pages/                   # composição da tela: chama hooks e monta componentes (sem lógica)
├── components/              # UI pura: recebe props, emite eventos (CustomerForm, CustomerCard, customerColumns)
└── store/                   # (opcional, evitar) slice Redux do módulo — registrado em module.ts → reducers
```

### Camadas dentro do módulo

```
API (JSON)  ⇄  api/ + mappers/  ⇄  hooks/  ⇄  pages/  ⇄  components/
   DTO            DTO→Model        regras      monta       só exibe
                  Model→Payload    e estados   a tela      e emite eventos
```

| Camada | Pode | Não pode |
|---|---|---|
| `components/` | Renderizar props, estado visual local (abrir/fechar), emitir eventos | Chamar API, usar hooks de RTK Query, `useNavigate` para regra, `toast`, cálculos de negócio |
| `pages/` | Chamar hooks do módulo e distribuir dados/handlers para componentes | Ter `if` de regra de negócio, `try/catch`, transformar dados |
| `hooks/` | Usar RTK Query, decidir, calcular, tratar erro, mostrar toast, navegar | Retornar JSX, conhecer DTOs |
| `mappers/` | Converter formatos (nomes, datas, enums, centavos→reais) | Chamar API, ter estado |
| `api/` | Definir endpoints, aplicar mappers | Lógica de tela |

## Regras de dependência

```
app  ──►  modules  ──►  shared
 │                        ▲
 └────────────────────────┘
```

| De \ Para | `app/` | `modules/X` (interno) | `modules/X/index.ts` | `shared/` |
|---|---|---|---|---|
| `app/` | ✅ | ❌ | ✅ | ✅ |
| `modules/Y` | só `app/hooks` (tipos) | ❌ | ✅ | ✅ |
| `modules/X` (ele mesmo) | só `app/hooks` | ✅ | — | ✅ |
| `shared/` | ❌ | ❌ | ❌ | ✅ |

- Exceção única: módulos podem importar `@/app/hooks` (hooks tipados do Redux). `app/hooks.ts`
  usa somente `import type` do store, então não cria ciclo em tempo de execução.
- Estas regras são verificadas no comando `revisar` e, quando possível, com
  `no-restricted-imports` no `.oxlintrc.json`.

## Módulos base

Todo app nasce com estes módulos (vindos do template):

| Módulo | Responsabilidade | Rotas |
|---|---|---|
| `auth` | **Entrar e sair**: identificar o usuário e proteger rotas. Funciona antes do login. | `/login`, `/forgot-password`, `/reset-password` (públicas) |
| `dashboard` | Página inicial com indicadores e gráficos. | `/dashboard` |
| `account` | **Minha conta**: o usuário logado cuidando dos próprios dados. Aberto pelo menu do avatar. Ao salvar o perfil, atualiza o usuário na sessão (`setSession`). | `/account/profile`, `/account/password`, `/account/preferences` |
| `customers` | **Exemplo de CRUD** (listagem com tabela/cards, criar, editar, excluir, permissões). Referência viva para o comando `modulo`; pode ser mantido, renomeado ou removido em cada app. | `/customers`, `/customers/new`, `/customers/:id/edit` |

`account` e `auth` são separados de propósito: `auth` cuida da **sessão** (público + guards);
`account` é uma **área logada** comum. `account` usa a sessão via `shared/session`, nunca arquivos internos de `auth`.
Gestão de **outros** usuários (admin) seria outro módulo (`users`).

## Template de referência

O padrão tem uma **implementação oficial**: o repositório template **`react-admin-template`**
(GitHub `ramersonrodrigues/react-admin-template`, marcado como template; cópia local em
`D:projetoseact-admin-template`).

- Contém toda a base (`app/`, `shared/`, tema, scripts, `vercel.json`, API simulada) e os módulos base.
- É **testado**: `npm run verify` passando, validado no celular/desktop, Lighthouse ≥ 90.
- **Tags = versões do padrão** (`v1.0.0`, `v1.1.0`…). A versão no topo deste arquivo e a última tag andam juntas.
- `novo-app` **copia** o template (não reescreve a base). `modulo` usa `src/modules/customers` como modelo.
  `atualizar` usa a diferença entre as tags do template para migrar apps.
- Se o template e este arquivo divergirem, **este arquivo manda** — e o template deve ser corrigido.

## Registro de módulos

`src/app/modules.ts` é o **único** lugar onde um módulo é ligado ao app:

```ts
export const modules: AppModule[] = [dashboardModule, customersModule]
```

Dele derivam: rotas protegidas (`router.tsx`), itens do menu lateral (`AppSidebar`) e
reducers de módulos (`store.ts`).
O tipo `AppModule` (em `shared/types/module.ts`):

```ts
import type { Reducer } from '@reduxjs/toolkit'
import type { RouteObject } from 'react-router'
import type { AppIcon } from '@/shared/theme/icons'

export interface NavItem {
  title: string          // texto em português
  to: string
  icon: AppIcon          // ícone do registro de ícones (não depende da biblioteca)
  permission?: string    // ex.: 'customers.view'
}
export interface AppModule {
  id: string
  routes: RouteObject[]  // filhos do AdminLayout
  nav?: NavItem[]
  reducers?: Record<string, Reducer> // slices do módulo (opcional, ver "Estado de módulo")
}
```

`AppIcon` é definido em `shared/theme/icons.ts` com apenas as props que o app usa, para que
qualquer biblioteca de ícones sirva:

```ts
/** Formato de um ícone no app: um componente que aceita className. */
export type AppIcon = ComponentType<{ className?: string }>
```

### Estado de módulo (slice Redux)

- **Evite** quando possível: estado de tela → `useState` no hook; dados do servidor → RTK Query;
  filtros → URL. Use slice só para estado compartilhado entre várias páginas do módulo
  (ex.: um carrinho, um assistente em etapas).
- O slice fica em `modules/x/store/xSlice.ts` e é registrado **no próprio `module.ts`**:
  `reducers: { [customersUiSlice.reducerPath]: customersUiSlice.reducer }` — mantendo o
  registro único em `app/modules.ts`.
- `app/store.ts` junta automaticamente os reducers de todos os módulos:

```ts
// Junta os reducers declarados por cada módulo em um único objeto.
const moduleReducers = Object.assign({}, ...modules.map((module) => module.reducers ?? {}))

export const store = configureStore({
  reducer: {
    [baseApi.reducerPath]: baseApi.reducer,
    session: sessionReducer,
    ...moduleReducers,
  },
  middleware: (getDefault) => getDefault().concat(baseApi.middleware),
})
```

- Os seletores do módulo tipam só a parte do estado que usam, sem depender do `RootState`:
  `export const selectWizardStep = (state: { customersUi: CustomersUiState }) => state.customersUi.step`.
  Use `createSlice({ name: 'customersUi', reducerPath: 'customersUi', ... })` para o nome bater.

## Rotas (React Router)

Use os recursos do React Router em vez de reinventá-los: **layouts aninhados**, **guards como
rotas**, **404**, **tela de erro**, **carregamento sob demanda** e **metadados** (`handle`).

### Árvore de rotas (`app/router.tsx`)

```tsx
export const router = createBrowserRouter([
  {
    // Raiz de tudo: barra de progresso, título da aba, restauração de rolagem.
    element: <RootLayout />,
    // Qualquer erro inesperado (inclusive ao renderizar uma página) cai aqui.
    errorElement: <RouteErrorPage />,
    // Mostrado na primeira abertura do app, enquanto a primeira página (lazy) é baixada.
    hydrateFallbackElement: <AppSplash />,
    children: [
      {
        // Páginas públicas (login, esqueci a senha) com layout próprio.
        // Quem já está logado é mandado para o início.
        element: <PublicOnlyRoute />,
        children: [{ element: <AuthLayout />, children: authModule.publicRoutes }],
      },
      {
        // Tudo daqui para baixo exige login.
        element: <RequireAuth />,
        children: [
          {
            // Layout do painel: sidebar + header + breadcrumb + <Outlet /> com a página.
            element: <AdminLayout />,
            // Erro numa página mostra a tela de erro DENTRO do layout (o menu continua disponível).
            errorElement: <RouteErrorPage />,
            children: [
              { index: true, element: <Navigate to="/dashboard" replace /> },
              ...modules.flatMap((module) => module.routes),
              // 404: qualquer endereço que não existe, mostrado dentro do layout.
              { path: '*', element: <NotFoundPage /> },
            ],
          },
        ],
      },
    ],
  },
])
```

### Peças e responsabilidades

| Peça | Onde | O que faz |
|---|---|---|
| `RootLayout` | `app/layout/` | `<Outlet />` + `<NavigationProgress />` + `<ScrollRestoration />` + título da aba via `handle.title` |
| `AuthLayout` | `app/layout/` | Tela centralizada para login (mobile first: formulário ocupa a largura no celular) |
| `AdminLayout` | `app/layout/` | `SidebarProvider` + `AppSidebar` + `AppHeader` (breadcrumb via `useMatches()`) + `<Outlet />` |
| `RequireAuth` / `PublicOnlyRoute` | `modules/auth/components/` | Guards como **rotas de layout**: renderizam `<Outlet />` ou `<Navigate />` |
| `RequirePermission` | `modules/auth/components/` | Lê `handle.permission` das rotas ativas; sem permissão → página "Acesso negado" |
| `NotFoundPage` | `app/pages/` | 404 amigável: mensagem, botão "Voltar ao início" e "Voltar" |
| `RouteErrorPage` | `app/pages/` | Usa `useRouteError()` + `isRouteErrorResponse()`; ver "Tratamento de erros" |
| `AppSplash` | `app/pages/` | Primeira carga: logo/nome do app + skeleton do layout |
| `NavigationProgress` | `app/layout/` | Barra fina no topo (`bg-primary`) quando `useNavigation().state === 'loading'` (troca de página com `lazy`) |

### Regras

- **Layouts são rotas sem `path`** com `<Outlet />` — nunca repetir sidebar/header dentro das páginas.
- **Guards são rotas de layout** — nunca `if (!user) navigate(...)` dentro de páginas.
- **Toda página é `lazy`** (arquivo separado, baixado só quando acessado).
- **`handle`** de cada rota: `{ title: 'Clientes', breadcrumb: 'Clientes', permission: 'customers.view' }`.
  - `title` → título da aba: `Clientes · <Nome do app>`.
  - `breadcrumb` → trilha no header (`useMatches()`).
  - `permission` → `RequirePermission`.
- **Navegação**: `<NavLink>` no menu (destaca o item ativo), `<Link>` para links internos (nunca
  `<a href>` interno), `useNavigate()` só dentro de hooks.
- **Parâmetros**: `useParams()` na página (repassa ao hook); filtros/paginação com `useSearchParams()` via `useTableParams`.
- **Depois do login**: voltar para a rota que o usuário tentou abrir (`location.state.from`).
- **Não usamos `loader`/`action`** do React Router para dados: dados vêm do RTK Query (cache,
  invalidação e estados num lugar só). Isso mantém um único jeito de buscar dados.
- **Sem rotas soltas**: rotas de módulos só via `modules.ts`; rotas de estrutura só em `router.tsx`.

## Estados de carregamento (Skeleton)

**Conteúdo carregando = skeleton**, no formato do conteúdo final. Spinner só dentro de botões
durante uma ação (salvar, excluir).

| Situação | O que mostrar |
|---|---|
| Primeira abertura do app | `AppSplash` (skeleton do layout) via `hydrateFallbackElement` |
| Troca de página (`lazy`) | Página atual continua visível + `NavigationProgress` no topo |
| Primeira carga dos dados da página (`isLoading`) | Skeleton do conteúdo (`TableSkeleton`, `CardListSkeleton`, `FormSkeleton`, `StatCardsSkeleton`, `ChartSkeleton`) |
| Recarregando com dados já na tela (`isRefreshing`: paginação, busca, refetch) | **Manter os dados** visíveis com `opacity-60` + `aria-busy` — não trocar por skeleton (evita "piscar") |
| Ação em andamento (salvar/excluir) | Botão desabilitado com spinner e texto ("Salvando…") |

- Skeletons genéricos ficam em `shared/components/skeletons/`; se a tela tem formato próprio,
  criar `XxxSkeleton` no módulo, ao lado do componente que ele imita (ex.: `CustomerCardSkeleton`).
- O skeleton imita **o mesmo layout responsivo** do conteúdo: no celular, skeleton de cards; a partir
  de `md:`, skeleton de tabela.
- Acessibilidade: contêiner com `aria-busy="true"` e texto `sr-only` "Carregando…".
- Hooks expõem os dois estados separados: `isLoading` (primeira carga → skeleton) e
  `isRefreshing` (recarga com dados → opacidade). Nunca "Carregando…" em texto solto nem spinner no lugar do conteúdo.

## Tratamento de erros

| Tipo de erro | Onde é tratado | O que o usuário vê |
|---|---|---|
| Erro ao buscar dados de uma tela | Hook (`hasError`) | `ErrorState` no lugar do conteúdo, com "Tentar novamente" |
| Erro ao salvar/excluir | Hook (`try/catch`) | `toast.error(...)` ou erro embaixo do campo (422) |
| Rota inexistente | `path: '*'` | `NotFoundPage` |
| Erro inesperado ao renderizar (bug) | `errorElement` → `RouteErrorPage` | Tela amigável com "Voltar ao início" e "Recarregar"; detalhes técnicos só em desenvolvimento |
| Falha ao baixar uma página nova depois de um deploy (`Failed to fetch dynamically imported module`) | `RouteErrorPage` | Recarrega a página **uma vez** automaticamente (marca em `sessionStorage` via `shared/lib/chunkReload.ts`), pois o deploy contínuo troca os arquivos |
| Sessão expirada / refresh falhou | `baseQueryWithReauth` | Volta ao `/login` com aviso "Sua sessão expirou" |
| Sem permissão (403) | `RequirePermission` / hook | Página "Acesso negado" ou toast |

- Nunca tela branca: toda rota tem um `errorElement` acima dela.
- Mensagens sempre em português e sem jargão ("Não foi possível carregar os clientes").

## Datas e dinheiro

Erros clássicos que o padrão evita — sempre resolvidos **no mapper** e com helpers de `shared/lib`.

### Datas (`shared/lib/dates.ts`)

- **Data e hora** (ex.: `created_at`): a API envia ISO 8601 com fuso (`2026-12-18T14:30:00Z`) →
  `parseDateTime(iso)` → `Date`.
- **Só data** (aniversário, vencimento — `2026-12-18`): **nunca** `new Date('2026-12-18')`, porque
  isso vira meia-noite em UTC e aparece como **dia 17** no Brasil. Use `parseDateOnly(texto)`
  (cria a data no fuso local) e, para enviar, `toDateOnlyString(date)`.
- Exibição só com `formatDate`, `formatDateTime`, `formatRelative` (Intl, `pt-BR`).
- Model tipa as datas como `Date`; DTO como `string`.

### Dinheiro (`shared/lib/money.ts`)

- Valores monetários são **inteiros em centavos** em todo o app (`priceCents: 12990` = R$ 129,90).
  Contas (somas, descontos, totais) sempre em centavos — nunca com números quebrados (`0.1 + 0.2 ≠ 0.3`).
- Conversão só nas bordas:
  - API → app: o mapper converte para centavos se a API mandar decimal (`toCents('129.90')`);
  - tela: `formatMoney(cents)` → `R$ 129,90`;
  - formulário: o campo de moeda trabalha em centavos (`FormMoneyInput`), convertendo a digitação.
- Pontos de fidelidade e quantidades também são **inteiros**.

## Acessibilidade

Faz parte do padrão (e ajuda muito no celular):

- **Contraste** WCAG AA nos tokens do tema, nos dois modos: texto ≥ 4.5:1, textos grandes e
  componentes de interface ≥ 3:1.
- **HTML semântico**: `<button>` para ações, `<Link>` para navegação, um `<h1>` por página
  (no `PageHeader`), títulos em ordem, listas como `<ul>`.
- **Formulários**: todo campo com `FieldLabel`; erros ligados ao campo (o `Field` do shadcn já faz).
- **Botões só com ícone** sempre com `aria-label` (e `Tooltip` com o mesmo texto).
- **Foco visível**: nunca remover o `outline`/`ring`; tudo acessível pelo teclado (Tab, Enter, Esc).
- **Não depender só de cor**: status com texto + cor (ex.: `Badge` "Inativo").
- Imagens com `alt`; ícones decorativos com `aria-hidden`.
- Respeitar `prefers-reduced-motion` (animações com `motion-safe:`).
- `<html lang="pt-BR">`; toasts já são anunciados pelo `sonner`.
- Verificação: `lighthouse_audit` (Chrome DevTools MCP) com acessibilidade **≥ 90** no `novo-app`
  e no `revisar`.

## Fluxo de dados

1. Página chama o hook de negócio do módulo (`useCustomerList()`), que por dentro usa o hook do RTK Query (`useListCustomersQuery(params)`).
2. `baseApi` usa `baseQueryWithReauth` → `fetchBaseQuery({ baseUrl: env.apiUrl, prepareHeaders })`.
3. `prepareHeaders` injeta `Authorization: Bearer <accessToken>` lido de `state.session.auth`.
4. Mutations invalidam tags (`{ type: 'Customer', id: 'LIST' }`) → listas recarregam sozinhas.
5. Respostas passam pelo **mapper** (`transformResponse`) antes de chegar ao hook: o app só enxerga Models.
6. Estado de UI local (modal aberto, aba ativa) fica em `useState`. Estado de filtros/paginação de listagens fica na **URL** (`useTableParams`).

## Autenticação

Decisão do usuário: **sem cookies**. O JSON de autenticação devolvido pela API fica salvo no
**`localStorage`** e os tokens vão no cabeçalho `Authorization`. Isso permite front e API em
domínios diferentes (basta CORS na API) e mantém a sessão ao recarregar a página.

### O que é salvo

Uma única chave por app: `<appId>:auth` (ex.: `fidelidade-web:auth`), com o JSON:

```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresAt": 1797465600000,
  "user": { "id": "1", "name": "Ana", "email": "ana@ex.com", "permissions": ["customers.view"] }
}
```

- `expiresAt` = momento (ms) em que o access token expira, calculado no login a partir de `expiresIn`.
- Salvar **somente** o necessário: nada de senha, documento, endereço ou outros dados pessoais sensíveis.

### Peças (todas em `shared/session/`)

| Arquivo | Responsabilidade |
|---|---|
| `authStorage.ts` | Única porta de acesso ao `localStorage`: `loadAuth()`, `saveAuth(auth)`, `clearAuth()`. Ao carregar, **valida o JSON com Zod**; se estiver corrompido/inválido, apaga e devolve `null`. Nenhum outro arquivo usa `localStorage` para auth. |
| `sessionSlice.ts` | Estado `{ auth: AuthData \| null }`; estado inicial vem de `loadAuth()` (sessão já existe ao abrir o app). Ações `setSession(auth)` e `clearSession()`. Reducers puros (sem `localStorage` dentro). |
| `sessionPersistence.ts` | `listenerMiddleware` do RTK: ao `setSession` → `saveAuth`; ao `clearSession` → `clearAuth` + `baseApi.util.resetApiState()`. |
| `sessionSync.ts` | Escuta o evento `storage` do navegador: se outra aba fez logout (chave removida) → `clearSession()`; se outra aba renovou o token → `setSession()`. Logout em uma aba sai de todas. |
| `selectors.ts` / `useHasPermission` / `<Can>` | Leitura de usuário, autenticação e permissões. |

O mapper do módulo `auth` (`toAuthData(dto)`) converte a resposta da API (`expiresIn` em segundos)
para `AuthData` (`expiresAt` em ms) antes de salvar.

### Renovação do token (`baseQueryWithReauth`)

1. Antes de cada requisição, se `expiresAt` já passou (com margem de 30 s), renova **antes** de enviar.
2. Se mesmo assim a API responder **401**, renova e repete a requisição **uma vez**.
3. Renovação = `POST /auth/refresh` com `{ refreshToken }` no corpo. Uma **trava** (promise
   compartilhada) garante que várias requisições simultâneas disparem **um único** refresh.
4. Sucesso → `setSession(novoAuth)` (salva o novo par de tokens). Falha → `clearSession()` e
   redireciona para `/login`.

### Guards

- `RequireAuth`: se não há `auth` na sessão → `/login` (guardando a rota de origem para voltar depois do login).
- `RequirePermission`: confere `handle.permission` da rota.
- Não há tela de "restaurando sessão": a sessão vem do `localStorage` de forma síncrona.

### Logout

`POST /auth/logout` com `{ refreshToken }` (o backend revoga) → `clearSession()` (limpa
`localStorage` e cache do RTK Query) → `/login`. Mesmo se a chamada à API falhar, a sessão local é limpa.

### Contrato esperado do backend

| Endpoint | Corpo | Resposta |
|---|---|---|
| `POST /auth/login` | `{ email, password }` | `{ accessToken, refreshToken, expiresIn, user }` |
| `POST /auth/refresh` | `{ refreshToken }` | `{ accessToken, refreshToken, expiresIn, user }` — **novo** refresh token a cada uso (rotação) |
| `POST /auth/logout` | `{ refreshToken }` | `204` — revoga o refresh token |
| `GET /auth/me` | — | `user` |

`user = { id, name, email, avatarUrl?, permissions: string[] }`

Requisitos para o backend (entram no padrão do `backend-architect`): access token curto
(**15 min**), refresh token com **rotação**, **revogação** e detecção de reuso (refresh antigo usado
de novo → revoga toda a sessão), CORS liberando apenas as origens do front.

Listagens paginadas: `GET /<recurso>?page=1&perPage=10&search=&sort=name&order=asc` →
`{ data: T[], meta: { page, perPage, total, totalPages } }`.
Esse é o `PaginatedDto<T>`. No app ele vira `Paginated<T> = { items: T[]; page; perPage; total; totalPages }` via `toPaginated`.

## Permissões

- Formato `"<modulo>.<acao>"`: `customers.view`, `customers.create`, `customers.update`, `customers.delete`.
- Rotas: `handle: { permission: 'customers.view' }` + guard `RequirePermission` no layout.
- Menu: itens com `permission` só aparecem se o usuário tiver.
- Botões/ações: `<Can permission="customers.delete">…</Can>` ou `useHasPermission()`.
- O front **esconde**; quem **garante** é o backend.

## Ambiente

`.env.example` (versionado) e `.env.development` (versionado, sem segredos):

```
VITE_API_URL=http://localhost:3333
```

Lidos só em `shared/config/env.ts`. Nunca colocar segredos em variáveis `VITE_*` (vão para o bundle).

## API simulada (json-server) — temporária e fácil de trocar

Enquanto o backend real não existe, o front conversa com uma API simulada feita com
**json-server 0.17.4** (usado como biblioteca, porque a v1 ainda é beta e não aceita rotas
customizadas). Ela é **descartável**: foi desenhada para ser trocada pela API real sem mexer no front.

### Por que trocar é fácil

1. **Isolada**: tudo fica em `mock-server/`, na raiz do projeto, **fora do `src/`**. Nenhum arquivo do
   front importa algo dela (regra automática `mock-import`).
2. **Mesmo contrato**: ela responde exatamente o contrato da API real definido neste arquivo
   (Autenticação, listagens `{ data, meta }`, erros 422, nomes de campo dos DTOs).
3. **Um único ponto de ligação**: o front só conhece `VITE_API_URL`.
4. **Mappers absorvem diferenças**: se a API real vier diferente em algum detalhe, ajusta-se o DTO e o
   mapper do módulo — páginas, hooks e componentes não mudam.

### Estrutura

```
mock-server/
├── server.cjs        # servidor: json-server + rotas de auth + tradução de paginação + 422 + atraso
├── auth.cjs          # login, refresh (rotação), logout, me — tokens falsos com expiração de 15 min
├── seed.cjs          # gera db.json com dados de exemplo (npm run mock:seed)
├── db.json           # "banco" (gerado; não versionar — está no .gitignore)
└── README.md         # o que é, como usar e como remover
```

- Porta: **3333** (`VITE_API_URL=http://localhost:3333` no `.env.development`).
- Usuário demo: `admin@demo.com` / `admin123` (todas as permissões).
- Atraso de ~300 ms em todas as respostas (para ver os skeletons funcionando).
- Traduz `page`, `perPage`, `search`, `sort`, `order` para o json-server e devolve `{ data, meta }`.
- Valida campos obrigatórios e duplicidade (e-mail) devolvendo **422** `{ message, errors: { campo: 'mensagem' } }`.
- Rotas protegidas exigem `Authorization: Bearer <token>` válido e não expirado (401 caso contrário).

### Scripts

```json
{
  "dev": "concurrently -n api,web -c blue,green \"npm:mock\" \"npm:dev:web\"",
  "dev:web": "vite",
  "mock": "node mock-server/server.cjs",
  "mock:seed": "node mock-server/seed.cjs"
}
```

- `npm run dev` → API simulada + front juntos (dia a dia, sem backend).
- `npm run dev:web` → só o front (usar quando a API real existir).

### Trocar pela API real (passo a passo)

1. Apontar `VITE_API_URL` para a API real (`.env.development` para todos ou `.env.local` só para você;
   na Vercel, por ambiente).
2. Usar `npm run dev:web` no dia a dia — ou mudar o script `dev` para `"vite"`.
3. Conferir as telas; se algum campo da API real for diferente, ajustar **só** `types/*.dto.ts` e
   `mappers/` do módulo.
4. Quando não precisar mais da simulação: apagar `mock-server/`, remover `json-server` e
   `concurrently` das `devDependencies` e os scripts `mock*`. O `revisar` aponta se sobrou algo.

## Verificação automática (barreira de deploy)

Como não há testes, as regras do padrão são conferidas por um **script** que roda antes de todo
deploy. Se alguma regra for violada, o build falha e **nada vai para produção**.

### Scripts do `package.json`

```json
{
  "check:architecture": "node scripts/check-architecture.mjs",
  "verify": "npm run lint && npm run check:architecture && npm run build"
}
```

- `vercel.json` → `"buildCommand": "npm run verify"` (a Vercel roda lint + arquitetura + build).
- Rodar `npm run verify` localmente antes de todo commit/push e ao final de qualquer tarefa do agente.
- `npm audit` **não** entra no `verify` (depende de rede e de alertas novos, deixaria deploys
  falhando sem mudança no código); ele roda no `novo-app` e no `revisar`.

### `scripts/check-architecture.mjs`

- Node puro (sem dependências), roda igual no Windows, no Linux e na Vercel.
- Percorre `src/`, aplica cada regra (arquivos-alvo + exceções + expressão regular) e imprime
  **em português** cada violação: `arquivo:linha`, regra e como corrigir. Termina com código `1`
  se houver violações, `0` se estiver tudo certo.
- As regras ficam numa lista no topo do arquivo, cada uma com `id`, `description`, `files`,
  `ignore`, `pattern` e `fix` — fácil de ler e de acrescentar regras novas.
- Exceção pontual: comentário `// architecture-ignore: <motivo>` na linha anterior. O motivo é
  obrigatório; o `revisar` lista todas as exceções para o usuário avaliar.

| id | Regra | Onde procura | Detecta |
|---|---|---|---|
| `shared-imports-module` | `shared/` não conhece módulos nem `app/` | `src/shared/**` | imports de `@/modules/` ou `@/app/` |
| `module-internal-import` | Módulo só usa o `index.ts` de outro módulo | `src/modules/**`, `src/app/**` | `@/modules/<x>/<algo>` vindo de fora do módulo `<x>` |
| `ui-calls-api` | Componente não chama API nem tem regra | `src/modules/*/components/**`, `src/shared/components/**` | hooks `use…Query`/`use…Mutation`, `toast.`, `.unwrap(`, imports de `api/`, `mappers/`, `*.dto` |
| `page-logic` | Página não tem lógica | `src/modules/*/pages/**` | `try {`, `.unwrap(`, hooks `use…Query`/`use…Mutation`, imports de `api/`, `mappers/`, `*.dto` |
| `dto-leak` | DTO só em `api/` e `mappers/` | `src/**` (exceto essas pastas e `types/*.dto.ts`) | imports de `*.dto` |
| `raw-http` | HTTP só pelo RTK Query | `src/**` (exceto `shared/api/`) | `fetch(`, `axios`, `XMLHttpRequest` |
| `env-access` | Env só em `shared/config/env.ts` | `src/**` (exceto esse arquivo) | `import.meta.env` |
| `storage-access` | Storage só em `authStorage.ts` | `src/**` (exceto `shared/session/authStorage.ts` e `shared/lib/chunkReload.ts`) | `localStorage`, `sessionStorage` |
| `hardcoded-color` | Cores só pelo tema | `src/**/*.tsx` (exceto `shared/theme/`, `shared/components/ui/`) | `bg-/text-/border-…-<cor>-<número>`, `#hex`, `rgb(`, `style={{ color` |
| `icon-import` | Ícones só pelo registro | `src/**` (exceto `shared/theme/icons.ts`, `shared/components/ui/`) | imports de `lucide-react` |
| `forbidden-libs` | Bibliotecas fora do padrão | `package.json` | `axios`, `formik`, `yup`, `@mui/`, `@mantine/`, `styled-components`, `@tanstack/react-table` ≥ 9 |
| `unsafe-html` | Anti-XSS | `src/**` | `dangerouslySetInnerHTML` |
| `no-any` | Tipos explícitos | `src/**` (exceto `shared/components/ui/`) | `: any`, `as any` |
| `file-header` | Todo arquivo comentado | `src/**/*.{ts,tsx}` (exceto `shared/components/ui/`, `*.d.ts`) | arquivo que não começa com comentário `/** … */` ou `//` |
| `date-from-text` | Datas só pelos helpers | `src/**` (exceto `shared/lib/dates.ts`) | `new Date(` com argumento (`new Date()` sem argumento é permitido) → usar `parseDateTime`/`parseDateOnly` |
| `internal-anchor` | Navegação interna pelo React Router | `src/**/*.tsx` | `<a href="/` (usar `<Link>`/`<NavLink>`) |
| `router-data-apis` | Dados só via RTK Query | `src/**/routes.tsx`, `src/app/router.tsx` | `loader:` ou `action:` em rotas |
| `mock-import` | Front não conhece a API simulada | `src/**` | imports de `mock-server` ou `json-server` |
| `console-log` | Sem logs esquecidos | `src/**` | `console.log(` |

Regras que dependem de julgamento (componente grande demais, regra pura que deveria ir para
`utils/`, mobile first visual, qualidade dos comentários) continuam no comando `revisar`.

Ao adicionar uma regra nova ao padrão que possa ser checada por texto, acrescente-a **também**
nesta tabela e no script dos apps.

## Deploy (Vercel)

**Deploy contínuo pela integração Git da Vercel** — ninguém faz deploy manual:

| Evento no GitHub | O que a Vercel faz |
|---|---|
| Push / merge na **`main`** | Build + deploy em **produção** (URL principal do app) |
| Push em qualquer outra branch | Build + deploy de **preview** (URL própria por branch) |
| Pull request | Preview + link comentado no PR |
| Build falhou | **Nada é publicado**; a versão anterior continua no ar |

- A branch de produção do projeto na Vercel é **`main`** (conferir em Settings → Git).
- Fluxo recomendado: trabalhar em branch (`feat/clientes`), abrir PR, conferir o preview, fazer merge na `main` → produção.
- Rollback: promover um deploy anterior pelo painel/MCP da Vercel (instantâneo).
- Variáveis de ambiente separadas por ambiente: **Production** (usada na `main`) e **Preview** (demais branches).

`vercel.json`:

```json
{
  "buildCommand": "npm run verify",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Variáveis na Vercel: `VITE_API_URL` (por ambiente). A API simulada não é publicada — previews e produção apontam para uma API real.

## Mobile first

- Escreva as classes **sem prefixo para o celular** e acrescente `sm:`/`md:`/`lg:` para telas maiores.
  Ex.: `grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4` (nunca o contrário com `max-*`).
- Largura mínima suportada: **360 px**. Alvos de toque com no mínimo **44 px** (`h-11`/`size-11`).
- Layout admin: no celular a sidebar vira gaveta (`Sheet` do `sidebar` do shadcn) aberta pelo
  `SidebarTrigger`; header compacto; ações principais acessíveis com o polegar.
- Listagens: no celular renderizam **cards** (`<XxxCard>`), a partir de `md:` renderizam a **tabela**.
  O `DataTable` aceita `renderMobileItem` para isso.
- Formulários: uma coluna no celular; `md:grid-cols-2` quando fizer sentido. Botões de ação
  ocupam a largura toda no celular (`w-full sm:w-auto`).
- Diálogos grandes viram `Sheet` de baixo para cima no celular.
- Verificação obrigatória no navegador: emular **360×740** (mobile) e **1440×900** (desktop)
  com o Chrome DevTools MCP (`emulate`/`resize_page`).

## Padrão Mapper (DTO ⇄ Model)

**Por quê**: a API e o app evoluem em ritmos diferentes. Se a API renomear `full_name` para
`name`, só o mapper muda — telas, hooks e componentes continuam iguais. E vice-versa.

- **DTO** (`*.dto.ts`): espelha o JSON da API exatamente (ex.: `snake_case`, datas como string,
  valores em centavos). Só `api/` e `mappers/` importam DTOs.
- **Model** (`*.model.ts`): o formato ideal para o app (`camelCase`, `Date`, reais, enums claros,
  campos derivados como `initials`). É o que hooks, páginas e componentes usam.
- **Mapper** (`mappers/<entidade>Mapper.ts`): funções puras e pequenas:
  - `toCustomer(dto): Customer` — entrada (API → app);
  - `toCustomerPayload(values): CustomerPayloadDto` — saída (formulário → API);
  - `toCustomerFormValues(model): CustomerFormValues` — quando o formulário de edição precisa de outro formato.
- Aplicação no RTK Query: `transformResponse: (dto: CustomerDto) => toCustomer(dto)` e
  `query: (values) => ({ ..., body: toCustomerPayload(values) })`.
- Paginação: `shared/api/pagination.ts` tem `PaginatedDto<T>` e `toPaginated(dto, mapItem)`.
- Erros de validação da API (422) também passam por mapper (`toXxxFieldErrors`) para converter os
  nomes de campo da API para os nomes do formulário.

## Hooks como camada de negócio

- Cada tela tem **um hook principal** que entrega tudo pronto: `useCustomerList()`,
  `useCustomerForm({ id })`. A página só chama o hook e repassa para os componentes.
- Hooks retornam objetos com nomes claros: dados (`customers`, `total`), estados (`isLoading`,
  `isEmpty`, `hasError`) e ações (`deleteCustomer`, `retry`, `goToEdit`).
- Regras puras e reaproveitáveis (ex.: calcular pontos, decidir se pode excluir) ficam em
  `utils/` como funções sem React — os hooks as usam. Assim a regra é fácil de ler e de testar depois.
- Hooks genéricos (sem domínio) vão para `shared/hooks/` (`useDebounce`, `useTableParams`, `useDisclosure`).

## Componentização

- Componente com **uma responsabilidade**; se o arquivo passar de ~150 linhas ou tiver mais de um
  "pedaço" de tela, divida.
- Tipos de componente:
  - `shared/components/ui/` — primitivos do shadcn (não editar regra de negócio aqui);
  - `shared/components/` — compostos genéricos (`PageHeader`, `DataTable`, `EmptyState`, `StatCard`);
  - `modules/x/components/` — específicos do domínio (`CustomerCard`, `CustomerForm`).
- Repetiu em dois módulos → mover para `shared/components/` (genérico, sem saber do domínio).
- Componentes recebem **Models** e callbacks por props; nunca DTOs, nunca hooks de API.

## Tema (cores, fontes, ícones)

Tudo que é visual e "de marca" fica em `src/shared/theme/`. Trocar a identidade de um app =
editar só essa pasta.

- `theme.css` — **tokens** em variáveis CSS (padrão shadcn, formato `oklch`) para claro e escuro:
  `--primary`, `--secondary`, `--accent`, `--destructive`, `--success`, `--warning`, `--background`,
  `--foreground`, `--muted`, `--border`, `--radius`, `--font-sans`, `--font-heading`, sombras e
  cores de gráfico (`--chart-1..5`). Expostos ao Tailwind via `@theme inline`.
- Componentes usam **só classes semânticas**: `bg-primary`, `text-muted-foreground`, `border-border`,
  `rounded-lg`, `font-heading`. Proibido `bg-blue-500`, hex/rgb inline ou fonte fixa.
- Fontes: instaladas com `@fontsource-variable/<fonte>` e importadas **apenas** em `theme.css`.
- Ícones: `shared/theme/icons.ts` reexporta os ícones do `lucide-react` com **nomes semânticos**
  (`export { Users as CustomersIcon, Trash2 as DeleteIcon }`). O app inteiro importa daqui —
  trocar um ícone ou a biblioteca de ícones é mudar um arquivo.
- Modo escuro via `next-themes` (classe `.dark`); todo token tem valor para os dois modos.
- Tokens podem ser gerados no Stitch (MCP `google-stitch`, design system) e copiados para `theme.css`.

## Comentários e simplicidade

O código deve ser entendido por um dev iniciante.

- **Todo arquivo** começa com um comentário curto: o que é e para que serve.
- **Toda função/hook/componente exportado** tem JSDoc curto em português: o que faz, o que recebe,
  o que devolve.
- Blocos não óbvios recebem comentário explicando o **porquê**, em linguagem simples.
- Prefira código explícito a código "esperto": `if` claro em vez de ternários aninhados; nomes
  completos (`customer`, não `c`); funções curtas; um `return` por componente com JSX legível.
- Não comente o óbvio (`// soma 1` em `i + 1`).

Exemplo:

```ts
/**
 * Mapper de clientes.
 * Traduz os dados que vêm da API (DTO) para o formato usado nas telas (Model) e vice-versa.
 * Se a API mudar o nome de um campo, só este arquivo precisa ser alterado.
 */

/** Converte um cliente vindo da API para o formato usado no app. */
export function toCustomer(dto: CustomerDto): Customer {
  return {
    id: String(dto.id),
    name: dto.full_name,
    // A API manda a data como texto; no app usamos Date para formatar com facilidade.
    createdAt: new Date(dto.created_at),
  }
}
```

## Segurança

- **Variáveis de ambiente**
  - Lidas e **validadas com Zod** só em `shared/config/env.ts`; se faltar/for inválida, o app falha
    na inicialização com mensagem clara. Nenhum outro arquivo lê `import.meta.env`.
  - Tudo com prefixo `VITE_` vai para o navegador → **nunca** colocar segredos (chaves privadas,
    senhas, tokens de serviços). Segredos ficam no backend.
  - Versionar só `.env.example` (e `.env.development` sem segredos). `.env.local`, `.env.*.local`
    e `.env.production` no `.gitignore`.
  - Na Vercel, variáveis configuradas por ambiente (Production / Preview / Development).
- **Autenticação no `localStorage`** (decisão do usuário). Risco conhecido: qualquer script que
  rode na página consegue ler o `localStorage`; se houver XSS, os tokens podem ser roubados.
  Por isso estas proteções são **obrigatórias**:
  - acesso ao storage **só** por `shared/session/authStorage.ts`, com JSON validado por Zod ao carregar;
  - access token curto (15 min) + refresh token com rotação, revogação e detecção de reuso (backend);
  - salvar só tokens, `expiresAt` e dados básicos do usuário — nunca senha ou dados pessoais sensíveis;
  - logout chama a API para revogar, limpa o storage e o cache (`baseApi.util.resetApiState()`) e
    sincroniza com as outras abas;
  - CSP rígida (abaixo) e regras anti-XSS — elas são a principal defesa desse modelo;
  - nenhum script de terceiros (analytics, chat, widgets) sem avaliar o risco com o usuário.
- **XSS**: proibido `dangerouslySetInnerHTML` (se inevitável, sanitizar com DOMPurify). Links
  externos com `rel="noopener noreferrer"`. Nunca montar URLs/HTML concatenando entrada do usuário.
- **Cabeçalhos HTTP** no `vercel.json`: `Content-Security-Policy` com `script-src 'self'` (sem
  `unsafe-inline`/`unsafe-eval`) e `connect-src 'self' <URL da API>` (incluir a URL da API de cada
  ambiente usado), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `X-Frame-Options: DENY`, `Permissions-Policy` restritiva, `Strict-Transport-Security`.
- **Dados sensíveis**: não logar tokens/dados pessoais no console; remover `console.log` antes do commit.
- **Dependências**: só versões com ≥ 7 dias; `npm audit` no `novo-app` e no `revisar`;
  nenhum pacote novo sem necessidade clara.
- **API simulada** nunca vai para produção: fica em `mock-server/` (fora do `src/`, fora do bundle),
  usa apenas `devDependencies` e tokens falsos; nenhum arquivo do `src/` a importa.
- Lembrete: o front **esconde**, o backend **protege** — permissões e validações sempre no backend também.

## Histórico de decisões

| Data | Decisão | Motivo |
|---|---|---|
| 2026-12-18 | React + Vite SPA (não Next.js) | Painéis admin autenticados não precisam de SSR/SEO. |
| 2026-12-18 | Estrutura por módulos | Isola funcionalidades; escala com muitos apps. |
| 2026-12-18 | RTK Query **sem Axios** | `fetchBaseQuery` + reauth cobre interceptors; uma dependência a menos. Axios só pontualmente se precisar de progresso de upload. |
| 2026-12-18 | React Hook Form + **Zod** (não Formik/Yup) | Integração nativa com `Field` do shadcn/ui; schemas geram tipos. |
| 2026-12-18 | TanStack Table fixada na **v8** | v9 tem API nova incompatível com o Data Table do shadcn. |
| 2026-12-18 | Sem testes por ora | Decisão do usuário; reavaliar (Vitest/Playwright) quando os apps amadurecerem. |
| 2026-12-18 | Repositórios separados por app (front e back) | Decisão do usuário. |
| 2026-12-18 | Mobile first obrigatório | Decisão do usuário; painéis também são usados no celular. |
| 2026-12-18 | Padrão Mapper (DTO ⇄ Model) | Isolar mudanças da API do restante do app e vice-versa. |
| 2026-12-18 | Regras de negócio em hooks (e `utils/` puras), nunca em componentes | Componentes simples e reaproveitáveis; lógica em um lugar só. |
| 2026-12-18 | Tema centralizado em `shared/theme/` (tokens CSS + registro de ícones) | Trocar cores/fontes/ícones de um app editando uma pasta. |
| 2026-12-18 | Código comentado para iniciantes | Decisão do usuário: qualquer dev iniciante deve entender. |
| 2026-12-18 | Envs validadas com Zod + cabeçalhos de segurança no deploy | Falhar cedo com config errada; reduzir superfície de XSS/clickjacking. |
| 2026-12-18 | Erros 422 traduzidos pelo mapper (`toXxxFieldErrors`) | Hooks não podem conhecer nomes de campo da API. |
| 2026-12-18 | `AppIcon` em vez de `LucideIcon` nos tipos | Trocar a biblioteca de ícones sem mexer nos tipos do app. |
| 2026-12-18 | Slices de módulo declarados em `AppModule.reducers` | Mantém o registro único em `app/modules.ts`. |
| 2026-12-18 | Ações de hooks estáveis (`useCallback`) | Evita re-renderizações e recriação de colunas/listas. |
| 2026-12-18 | Auth (JSON com tokens) no `localStorage`, sem cookies | Decisão do usuário: simplicidade, sessão mantida ao recarregar e API em qualquer domínio. Mitigações obrigatórias na seção Segurança. |
| 2026-12-18 | Deploy contínuo: push na `main` → produção; outras branches → preview | Decisão do usuário; deploy sem passos manuais. |
| 2026-12-18 | `check:architecture` + `verify` como comando de build da Vercel | Sem testes, as regras do padrão viram barreira automática: violou, não publica. |
| 2026-12-18 | Recursos do React Router obrigatórios (layouts, guards como rotas, 404, errorElement, lazy, handle) | Não reinventar o que o roteador já resolve; nunca tela branca. |
| 2026-12-18 | Loading com skeleton; spinner só em botões | Menos "pulos" de layout e sensação de app mais rápido. |
| 2026-12-18 | Datas só-data sem `new Date(texto)`; dinheiro em centavos | Evitar dia errado por fuso e erros de arredondamento. |
| 2026-12-18 | Acessibilidade WCAG AA + Lighthouse ≥ 90 | Uso por todos, inclusive no celular. |
| 2026-12-18 | Versionamento do padrão + comando `atualizar` | Saber em que versão cada app está e migrar com segurança. |
| 2026-12-18 | `.npmrc` com `save-exact=true` | Versões fixas no `package.json`, builds reproduzíveis. |
| 2026-12-18 | Aviso de alterações não salvas em formulários | Evitar perda de dados ao sair da página. |
| 2026-12-18 | API simulada com json-server 0.17.4 em `mock-server/` (substitui MSW) | Mais realista (HTTP de verdade, dados persistem); isolada e com o mesmo contrato da API real para trocar só pelo `VITE_API_URL`. |
| 2026-12-18 | Módulos base `auth`, `dashboard`, `account` + exemplo `customers` | `account` (minha conta) separado de `auth` (sessão); `customers` como modelo vivo de CRUD. |
| 2026-12-18 | Template de referência `react-admin-template` (tags = versões do padrão) | Base idêntica e testada em todos os apps; `novo-app` copia em vez de reescrever. |
| 2026-12-19 | Processo de trabalho | Engenharia de loop adotada: todo comando roda implementar/verificar/corrigir com verificador subagente separado (código + navegador a fundo, nunca corrige); orçamento de 5 tentativas, mesmo erro 2x = travado; estados terminais nomeados; memória em `.devin/decisions.md` por app; manutenção contínua com aviso rápido ao abrir o app. Especificação em `loop-engineering.md`. |

## Versões do padrão

Versionamento semântico do padrão:

- **major** (2.0.0): muda estrutura/obrigações — apps precisam de migração.
- **minor** (1.1.0): regra ou peça nova compatível — apps podem adotar aos poucos.
- **patch** (1.0.1): correção de texto/exemplo, sem impacto nos apps.

Toda mudança no padrão: atualizar a versão no topo deste arquivo, registrar aqui o que mudou e
o que um app precisa fazer para migrar (usado pelo comando `atualizar`).

| Versão | Data | Mudanças | Como migrar um app |
|---|---|---|---|
| 1.0.0 | 2026-12-18 | Versão inicial do padrão. | — |
