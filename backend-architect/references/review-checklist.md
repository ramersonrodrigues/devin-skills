# Checklist de revisão — backend

Use no comando `revisar` (relatório, sem alterar nada) e como critério do verificador no loop.
Severidades: **crítico** (quebra contrato, segurança ou dados) / **importante** (quebra padrão) /
**sugestão** (melhoria).

## Contrato (api-contract.md)

- [ ] **Crítico**: respostas de auth no formato exato (camelCase: accessToken/refreshToken/expiresIn/user).
- [ ] **Crítico**: listas paginadas com `{ data, meta: { page, perPage, total, totalPages } }` — meta camelCase.
- [ ] **Crítico**: 422 como `{ message, errors: { campo: 'uma string' } }` — nunca array por campo.
- [ ] **Crítico**: datas só-data como `YYYY-MM-DD` puro; dinheiro em `_cents` inteiro.
- [ ] **Importante**: status certos — 201 na criação, 204 em delete/logout, 404/403/401 conforme o caso.
- [ ] **Importante**: mensagens de erro em pt-BR, prontas para o usuário final.

## Camadas (architecture.md)

- [ ] **Crítico**: controller nenhum importa model ou repository (só service + validators).
- [ ] **Importante**: service nenhum recebe `HttpContext` nem importa nada de HTTP.
- [ ] **Importante**: repository nenhum contém regra de negócio (ifs de decisão fora de query).
- [ ] **Importante**: validação de formato só em validators VineJS; validação de estado (unicidade) só em services.
- [ ] **Sugestão**: controllers enxutos — validar, chamar, responder.

## Segurança

- [ ] **Crítico**: nenhum segredo/senha/token commitado ou logado; `.env` fora do git, `.env.example` sem valores reais.
- [ ] **Crítico**: hash de senha nunca serializado (checar models User e todas as respostas).
- [ ] **Crítico**: ordenação por allowlist de colunas — nenhum `sort` passado direto à query; busca com ilike escapando `%`/`_`.
- [ ] **Crítico**: rate limit ativo em `/auth/login` e `/auth/forgot-password`.
- [ ] **Importante**: rotas internas inexistentes públicas (`/users` não é listável); `/health` responde só `{status:'ok'}`.
- [ ] **Importante**: CORS restrito às origens configuradas — nunca `*` em produção.

## Auth

- [ ] **Crítico**: rotação de refresh implementada (token usado morre) e reuso revoga **todas** as sessões do usuário.
- [ ] **Crítico**: access token com expiração de 15 min; refresh expira também (30 dias).
- [ ] **Importante**: logout idempotente (204 mesmo com token inexistente).
- [ ] **Importante**: reset de senha revoga sessões e invalida o token após uso; forgot-password nunca revela se o e-mail existe.

## Permissões

- [ ] **Importante**: toda rota de recurso tem `middleware.permission(...)` com a permissão certa.
- [ ] **Importante**: mapa fixo cobre todos os recursos; login/`me` entregam `permissions` resolvidas.
- [ ] **Sugestão**: permissões seguem `<recurso>.<ação>` consistente.

## Banco e migrations

- [ ] **Crítico**: nenhuma migration aplicada em produção foi editada (correção = migration nova).
- [ ] **Importante**: colunas snake_case, timestamps em todas as tabelas, tipos corretos (date vs timestamp, integer para cents).
- [ ] **Importante**: testes rodam em transação com rollback — nenhum teste grava de verdade.

## Testes

- [ ] **Importante**: `npm test` verde; suites de auth e de cada recurso cobrindo o mínimo da receita
      (paginação, busca, ordenação, 422, permissões, datas).
- [ ] **Importante**: todo endpoint novo/alterado no diff tem teste do caminho feliz e dos erros.
- [ ] **Sugestão**: testes independentes — nenhum depende de dados de outro teste.

## Código

- [ ] **Importante**: comentários em pt-BR nas partes não óbvias; código em inglês.
- [ ] **Importante**: arquivos do framework criados/atualizados no espírito do ace CLI (nomes e lugares certos).
- [ ] **Sugestão**: sem abstrações prematuras; sem código morto.

## Docker e CI

- [ ] **Importante**: Dockerfile multi-stage, usuário não-root, sem devDependencies na imagem final.
- [ ] **Importante**: workflow deploya só com verify verde; imagem tagueada por commit/versão.
- [ ] **Sugestão**: `.dockerignore` enxuto.
