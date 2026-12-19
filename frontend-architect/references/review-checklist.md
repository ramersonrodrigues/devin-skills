# Checklist de revisão (comando `revisar`)

Não altere arquivos durante a revisão. Use busca (`rg`) e leitura para coletar evidências.
Classifique cada achado como **Crítico**, **Importante** ou **Sugestão**, sempre com `arquivo:linha`
e a correção recomendada.

**Comece rodando `npm run check:architecture`** e inclua no relatório tudo que ele acusar; depois
siga o checklist para o que o script não cobre. Liste também todas as exceções
`// architecture-ignore` encontradas, com o motivo, para o usuário avaliar.

## Crítico — quebra o padrão ou é risco

- [ ] **Barreira de deploy ausente ou desligada**: falta `scripts/check-architecture.mjs`, falta o script
      `verify` no `package.json`, `vercel.json` sem `"buildCommand": "npm run verify"`, regras removidas/comentadas
      do script, ou `npm run verify` falhando.

- [ ] **Segurança**: `localStorage`/`sessionStorage` acessado fora de `shared/session/authStorage.ts` (`rg "localStorage|sessionStorage" src --glob "!src/shared/session/authStorage.ts" --glob "!src/shared/lib/chunkReload.ts"`); `authStorage` sem validação Zod; dados sensíveis salvos; logout sem limpar storage/cache; segredos em variáveis `VITE_*`;
      `dangerouslySetInnerHTML` com conteúdo da API.
- [ ] **Fronteiras**: `shared/` importando `@/modules/*` ou `@/app/*`
      (`rg "from '@/(modules|app)/" src/shared`).
- [ ] **Fronteiras**: módulo importando interno de outro módulo
      (`rg "from '@/modules/[^/']+/" src/modules` — tudo que não for o próprio módulo é violação).
- [ ] **HTTP fora do RTK Query**: `fetch(`, `axios`, `XMLHttpRequest` em `modules/` ou componentes
      (`rg "fetch\(|axios" src --glob '!src/shared/api/**'`).
- [ ] **Bibliotecas fora do padrão**: Axios, Formik, Yup, MUI, Mantine, styled-components, TanStack Table v9 no `package.json`.
- [ ] `npm run build` falha ou `npm run lint` com erros.
- [ ] **Envs**: `import.meta.env` fora de `shared/config/env.ts` (`rg "import\.meta\.env" src --glob '!src/shared/config/env.ts'`);
      `env.ts` sem validação Zod; arquivos `.env.local`/`.env.production` versionados (`git ls-files | rg "^\.env"`);
      segredo em variável `VITE_*`.
- [ ] **Cabeçalhos de segurança** ausentes no `vercel.json` (CSP, nosniff, Referrer-Policy, X-Frame-Options, HSTS).
- [ ] `npm audit` com vulnerabilidades altas/críticas.
- [ ] **Regra de negócio em componente**: arquivos de `components/` usando hooks de RTK Query,
      `toast`, `useNavigate`, `.unwrap()`, ou importando `api/`/`mappers/`/DTOs
      (`rg "use\w+(Query|Mutation)\(|toast\.|unwrap\(|from '\.\./(api|mappers)/|\.dto'" src/modules/*/components src/shared/components`).
- [ ] **DTO vazando**: DTO importado fora de `api/` e `mappers/`
      (`rg "\.dto'" src --glob '!**/api/**' --glob '!**/mappers/**'`);
      endpoint sem `transformResponse` com mapper.
- [ ] **Nomes de campo da API em hooks/páginas** (ex.: `full_name`, `created_at` fora de `types/*.dto.ts`, `mappers/` e `api/`).

## Importante — consistência

- [ ] Estrutura de pastas igual a `architecture.md` (`app/`, `modules/`, `shared/`) e módulos base presentes (`auth`, `dashboard`, `account`).
- [ ] **API simulada**: `src/` importando `mock-server`/`json-server`; `mock-server/` ainda presente (com scripts `mock*`, `json-server`, `concurrently`) quando o app já usa API real — sugerir a remoção.
- [ ] Todo módulo tem `index.ts`, `module.ts`, `routes.tsx` e está registrado **somente** em `src/app/modules.ts`.
- [ ] Rotas registradas fora do `modules.ts`/`router.tsx` (rotas "soltas").
- [ ] Endpoints via `baseApi.injectEndpoints`; tags declaradas em `tagTypes`; mutations invalidam as tags corretas.
- [ ] Formulários com React Hook Form + Zod + wrappers de `shared/components/form`; `defaultValues` completos.
- [ ] Mensagens de validação e textos de UI em português; nomes de código em inglês.
- [ ] Listagens com `DataTable` server-side e parâmetros na URL (`useTableParams`).
- [ ] Páginas tratam carregando / recarregando / vazio / erro.
- [ ] **Loading**: conteúdo carregando com skeleton no formato final (cards no celular, tabela no desktop);
      sem spinner/"Carregando…" no lugar do conteúdo; recarga mantém os dados com opacidade; hooks expõem `isLoading` e `isRefreshing`.
- [ ] **Rotas**: `router.tsx` segue a árvore da seção Rotas (`RootLayout` com `errorElement` e `hydrateFallbackElement`,
      guards como rotas de layout, `AdminLayout` com `errorElement`, `path: '*'` → `NotFoundPage`); páginas com `lazy`;
      `handle` com `title`/`breadcrumb`/`permission`; nenhum layout repetido nem guard dentro de página.
- [ ] **Erros**: `RouteErrorPage` trata 404/erro inesperado e recarrega uma vez em falha de chunk; nenhuma tela branca possível.
- [ ] **Datas/dinheiro**: datas só-data com `parseDateOnly`/`toDateOnlyString`; dinheiro em centavos inteiros; formatação só com helpers.
- [ ] **Formulários**: aviso de alterações não salvas (`useUnsavedChangesGuard` + `UnsavedChangesDialog`).
- [ ] **Acessibilidade**: `lighthouse_audit` ≥ 90; botões só com ícone com `aria-label`; campos com label; foco visível;
      status não indicado só por cor; contraste AA nos tokens (claro e escuro).
- [ ] Ações destrutivas com `ConfirmDialog`.
- [ ] Permissões: rotas com `handle.permission`, menu filtrado, botões com `<Can>`.
- [ ] Erros mostrados com `toast.error(getErrorMessage(e))`; sucesso com `toast.success`.
- [ ] Uso de `any` (`rg ": any|as any" src`).
- [ ] **Páginas com lógica**: `try/catch`, cálculos ou transformação de dados em `pages/` (devem estar em `hooks/`).
- [ ] Módulo sem `types/*.dto.ts`, `types/*.model.ts` e `mappers/`.
- [ ] **Mobile first**: uso de `max-sm:`/`max-md:` para corrigir celular; larguras fixas em px que
      quebram em 360 px; listagem sem versão em cards no celular; botões sem `w-full sm:w-auto`;
      grid que não começa em `grid-cols-1`. Validar no navegador em 360×740.
- [ ] **Tema**: cores fixas (`rg "(bg|text|border|ring|fill|stroke)-(red|blue|green|yellow|gray|slate|zinc|neutral|purple|pink|orange|indigo|emerald|sky)-[0-9]|#[0-9a-fA-F]{3,6}\b|rgb\(" src --glob '!src/shared/theme/**'`),
      fontes fixas, `style={{ color`; ícones importados de `lucide-react` fora de `shared/theme/icons.ts`
      e `shared/components/ui/` (`rg "from 'lucide-react'" src --glob '!src/shared/theme/**' --glob '!src/shared/components/ui/**'`).
- [ ] **Comentários**: arquivos sem comentário de cabeçalho; exports sem JSDoc; nomes abreviados
      (`c`, `d`, `tmp`, `data2`); ternários aninhados; funções longas difíceis de seguir.
- [ ] **Componentização**: componentes > ~150 linhas ou com várias responsabilidades.
- [ ] Componentes duplicados que deveriam estar em `shared/` (mesmo componente em 2+ módulos).

## Sugestão — melhoria

- [ ] Páginas não carregadas com `lazy` nas rotas.
- [ ] Ações de hooks sem `useCallback` ou `?? []` criando arrays novos a cada render (causa re-renderizações desnecessárias).
- [ ] Regras puras dentro de hooks que poderiam ir para `utils/` (funções sem React, mais fáceis de entender e testar).
- [ ] Tokens do tema sem valor para o modo escuro.
- [ ] Imports relativos longos (`../../..`) em vez de `@/`.
- [ ] Dependências desatualizadas ou não usadas (`npm outdated`, imports órfãos).
- [ ] `README.md`/`AGENTS.md` sem instruções de execução ou desatualizados; `AGENTS.md` sem `frontend-standard` ou com versão
      anterior à atual do padrão (sugerir `atualizar`).
- [ ] `.npmrc` sem `save-exact=true` ou dependências com `^`/`~` no `package.json`.
- [ ] `vercel.json` ausente (rotas da SPA dão 404 em refresh).

## Formato do relatório

```
## Revisão de arquitetura — <app>
Resumo: X críticos, Y importantes, Z sugestões.

### Crítico
1. <título> — `src/caminho/arquivo.tsx:42`
   Problema: ...
   Correção: ...

### Importante
...

### Sugestão
...
```

Encerre oferecendo corrigir (todos, só críticos, ou itens escolhidos).
