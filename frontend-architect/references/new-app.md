# Receita: criar um app novo

Um app novo **nasce de uma cópia do template de referência** (`react-admin-template`) — a base
não é reescrita. O trabalho do agente é copiar, personalizar, gerar os módulos pedidos, verificar
e configurar a infraestrutura.

## Contexto do usuário (padrões)

| Item | Valor |
|---|---|
| Pasta base dos projetos | `D:\projetos\` |
| Template | `https://github.com/ramersonrodrigues/react-admin-template` (cópia local `D:\projetos\react-admin-template`) |
| Dono no GitHub | `ramersonrodrigues` (Git via HTTPS, Git Credential Manager) |
| Time na Vercel | `ramersonrodrigues-projects` (`team_3KkFHLs6hzkt6Fus4xOCNa8K`) |
| Nome do repositório | `<nome-do-app>-web` (backend será `<nome-do-app>-api`) |
| Visibilidade | Privado, salvo se o usuário pedir público |

Confirme esses valores com o usuário antes de criar algo externo.

## 1. Confirmar com o usuário

- Nome do app (kebab-case) e título exibido na interface.
- Cor primária e fonte da marca (ou gerar um design system no Stitch).
- Módulos a criar além dos módulos base (`auth`, `dashboard`, `account`).
- O que fazer com o módulo de exemplo `customers`: manter, adaptar para outra entidade ou remover.
- URL da API real, se já existir — senão o app usa a API simulada (`mock-server/`).
- Se quer infraestrutura agora (GitHub + Vercel).

## 2. Copiar o template

Use a **última tag** do template (igual à versão no topo de `architecture.md`):

```bash
# na pasta base
git clone --depth 1 --branch v<versão> https://github.com/ramersonrodrigues/react-admin-template.git <nome>-web
cd <nome>-web
# a pasta foi criada agora pelo clone: remover o histórico do template e começar um histórico próprio
rm -rf .git && git init -b main
npm install
```

O `package-lock.json` e o `.npmrc` (`save-exact=true`) vêm do template, então as versões são as
mesmas já testadas. Não atualize dependências neste momento.

## 3. Personalizar

1. **Identidade**:
   - `package.json` → `name: "<nome>-web"`;
   - `src/shared/config/app.ts` → `appId: '<nome>-web'` (chave do `localStorage`) e `appName: '<Título>'`;
   - `index.html` → `<title>`.
2. **Tema** (`src/shared/theme/`): cores da marca nos tokens de `theme.css` (claro e escuro, mantendo
   contraste AA), fonte (`@fontsource-variable/<fonte>` instalada com `npm_config_before`) e ícones
   em `icons.ts` se a marca pedir.
3. **Módulo de exemplo `customers`**: manter, adaptar (renomear entidade seguindo `module-recipe.md`)
   ou remover (apagar a pasta, tirar de `app/modules.ts`, da tag em `baseApi.tagTypes` e de
   `mock-server/`).
4. **API**:
   - sem backend ainda → manter `mock-server/` e acrescentar nele as rotas/dados dos módulos novos;
   - com backend → `VITE_API_URL` apontando para ele e seguir "Trocar pela API real" (`architecture.md`).
5. **Documentos**: `README.md` (nome, como rodar, credenciais demo) e `AGENTS.md` do app com
   `frontend-standard: <versão>`, comandos e "segue o padrão frontend-architect".
6. **Memória**: substitua o `.devin/decisions.md` copiado do template por um novo, com uma única
   entrada registrando como o app nasceu (nome, módulos iniciais, origem da cópia e versão do padrão).

## 4. Módulos pedidos

Para cada módulo: seguir `module-recipe.md`, usando `src/modules/customers` como modelo vivo.

## 5. Verificar (loop: você, depois o verificador subagente)

**Seu ciclo (criador):** `npm run verify` sem erros; `npm audit` sem altas/críticas; `npm run dev`
subindo sem erro. Corrija o que falhar dentro do orçamento de `loop-engineering.md`.

**Depois o verificador subagente** (contexto limpo, nunca corrige — ver `loop-engineering.md` §2),
com o app rodando (`npm run dev`) e o **Chrome DevTools MCP**, em **360×740** e **1440×900**:
   - login com o usuário demo, todos os itens do menu (gaveta no celular), minha conta, tema claro/escuro, sair;
   - endereço inexistente → `NotFoundPage` dentro do layout; título da aba muda a cada página;
   - com `Slow 4G` emulado: `AppSplash` na primeira abertura, `NavigationProgress` ao trocar de página, skeletons;
   - `lighthouse_audit`: acessibilidade **≥ 90**;
   - console sem erros;
   - e os fluxos de cada módulo criado (criar, editar, excluir, erro 422, aviso de alterações não salvas).

## 6. Infraestrutura (pedir confirmação antes de cada item)

1. **Git local**: commit inicial (mensagem em português).
2. **GitHub** (MCP `github`): criar repositório `<nome>-web` (privado) → `git remote add origin`
   → `git push -u origin main`.
3. **Vercel** (MCP `vercel`): `create_git_project` com `repo: ramersonrodrigues/<nome>-web` e o
   `teamId` do usuário; `VITE_API_URL` por ambiente (Production e Preview) apontando para uma API
   real (a API simulada não é publicada). Confirmar que a **branch de produção é `main`**: todo push
   na `main` publica em produção; outras branches geram previews. Acompanhar o primeiro deploy
   (`open_deployments`) e testar a URL no navegador.
   - Se ainda não existe API real, avisar o usuário: o deploy funciona, mas as telas não terão dados
     até a API existir. Pode-se adiar a Vercel.
4. Registrar no `AGENTS.md` do app: URL do repositório, projeto Vercel, URLs de produção/preview.

## 7. Entregar

Resumo final ao usuário: o que foi criado, como rodar (`npm run dev`), credenciais demo, links
(GitHub, Vercel) e próximos passos (ex.: `modulo <nome>`).

---

## Apêndice — Manutenção do template

O template é a implementação oficial do padrão. Regras:

1. **Mudou o padrão → muda o template**, na mesma ordem: referência da skill → template →
   `npm run verify` + validação no navegador → commit → **tag** `v<nova versão>` → push.
2. A tag do template e a versão no topo de `architecture.md` sempre iguais.
3. Atualizar dependências do template só de propósito, com `npm_config_before`, rodando o `verify`
   e testando no navegador; registrar em "Versões do padrão".

### Como a base foi montada (para refazer ou atualizar)

Use `npm_config_before=<hoje − 7 dias>` e `CI=true` em todos os comandos de instalação.

```bash
npx -y create-vite@<versão> react-admin-template --template react-ts --no-interactive
cd react-admin-template
echo "save-exact=true" > .npmrc
npm install
npm install @reduxjs/toolkit react-redux react-router react-hook-form zod @hookform/resolvers \
  @tanstack/react-table@^8 recharts sonner lucide-react tailwindcss @tailwindcss/vite next-themes
npm install -D prettier prettier-plugin-tailwindcss json-server@0.17.4 concurrently
npx -y shadcn@<versão> init -t vite -b radix -p nova --no-monorepo -y
```

- `vite.config.ts`: plugins `react()` e `tailwindcss()`; alias `@` → `./src`.
- `tsconfig.json` e `tsconfig.app.json`: `"paths": { "@/*": ["./src/*"] }` (sem `baseUrl`).
- `components.json` → `aliases` apontando para `@/shared/...` (`components`, `ui`, `lib`, `hooks`,
  `utils: @/shared/lib/utils`); mover `src/components/ui` e `src/lib/utils.ts` para `src/shared/`.
- Componentes shadcn: `input label card table dialog alert-dialog dropdown-menu select badge separator
  skeleton sidebar breadcrumb avatar sonner chart tooltip sheet field textarea`
  (`npx -y shadcn@<versão> add -y -o ...`).

Observações conhecidas:
- shadcn 4.x: formulário é o componente **`field`** (não existe mais `form`); componentes importam
  `cn` do pacote **`cn`** (oficial); `init` sem `-p <preset>` trava num prompt; `add` sem `-o` trava
  perguntando para sobrescrever; `tooltip` exige `TooltipProvider` e `sonner` usa `next-themes`.
- TanStack Table: fixar **v8** (a v9 mudou a API).
- json-server: usar **0.17.4** como biblioteca (a v1 é beta e não aceita rotas customizadas). O
  `router` dele tem um app Express próprio: para saber se a requisição é paginada dentro de
  `router.render`, guarde a informação em `res.locals` no middleware de tradução (o `req.query`
  pode não refletir as alterações).
- `create-vite` atual usa **oxlint** como linter e TypeScript 7.
