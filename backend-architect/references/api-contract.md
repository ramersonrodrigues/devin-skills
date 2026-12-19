# Contrato de API

**Este é o documento mais importante do padrão de backend.** Ele é o contrato exato que o frontend
consome — o mesmo implementado pelo mock-server do `react-admin-template`. A API real é um
**substituto perfeito** do mock: trocar um pelo outro é mudar apenas `VITE_API_URL` no frontend.

- **Nunca mude nada aqui unilateralmente.** Contrato só muda com o frontend junto, coordenado.
- Mensagens em **pt-BR**: o frontend exibe `message` direto para o usuário.
- Atenção às **exceções de formato** marcadas com ⚠️ — elas existem porque o frontend já as consome
  assim. Não "corrija" a inconsistência: ela é o contrato.

## Formato geral

### Erros

| Status | Formato | Quando |
|---|---|---|
| 401 | `{ "message": "..." }` | Não autenticado, sessão inválida/expirada/revogada, login errado |
| 403 | `{ "message": "..." }` | Autenticado sem a permissão exigida |
| 404 | `{ "message": "..." }` | Recurso inexistente |
| 422 | `{ "message": "...", "errors": { "<campo>": "<mensagem>" } }` | Validação — **uma mensagem por campo** ⚠️ (string, não array) |
| 500 | `{ "message": "Erro interno." }` | Inesperado — nunca vazar detalhes |

### Listas paginadas

Query string (⚠️ **camelCase nos parâmetros**):

```
GET /customers?page=2&perPage=10&search=ana&sort=created_at&order=desc
```

| Parâmetro | Default | Observação |
|---|---|---|
| `page` | 1 | 1-based |
| `perPage` | 10 | Máximo recomendado: 100 |
| `search` | — | Busca textual nos campos pesquisáveis do recurso |
| `sort` | — | Coluna em **snake_case** (ex.: `created_at`); ignore silenciosamente colunas não permitidas |
| `order` | `asc` | `asc` ou `desc` |

Resposta (⚠️ **meta em camelCase**):

```json
{
  "data": [ { "id": 1, "full_name": "...", "created_at": "..." } ],
  "meta": { "page": 2, "perPage": 10, "total": 42, "totalPages": 5 }
}
```

- Itens de `data` em **snake_case** (colunas do banco).
- `totalPages` nunca é menor que 1.
- Lista sem `page` na query pode ser rejeitada ou paginada com defaults — o frontend sempre manda.

### Datas e dinheiro

- Datas com hora: ISO 8601 UTC (`2026-01-15T13:45:00.000Z`).
- Datas sem hora (ex.: `birth_date`): string `YYYY-MM-DD` **pura** — nunca com hora/fuso
  (o frontend depende disso para não perder um dia na conversão).
- Dinheiro: inteiros em centavos com sufixo `_cents` (ex.: `revenue_cents`).

---

## Auth

Base: `/auth`. Respostas de auth usam **camelCase** ⚠️ (`accessToken`, `avatarUrl`) — exceção ao
snake_case, porque o frontend já consome assim.

### Objeto `user` de auth (login/refresh/me)

```json
{
  "id": 1,
  "name": "Admin Demo",
  "email": "admin@demo.com",
  "avatarUrl": null,
  "permissions": ["customers.view", "customers.create", "..."]
}
```

`permissions` é a lista **resolvida** a partir do role (ver architecture.md → Permissões).

### POST /auth/login

Body: `{ "email": "...", "password": "..." }`

- **200**: `{ "accessToken", "refreshToken", "expiresIn": 900, "user" }`
- **401**: `{ "message": "E-mail ou senha inválidos." }` — mesma resposta para e-mail inexistente
  ou senha errada (não revelar qual dos dois falhou).
- Rate limited.

### POST /auth/refresh

Body: `{ "refreshToken": "..." }`

- **200**: mesmo formato do login — um **par novo** de tokens (rotação: o refresh usado morre).
- **401** token inexistente/expirado: `{ "message": "Sessão inválida. Entre novamente." }`
- **401** token **reutilizado** (já usado antes): revoga **todas** as sessões do usuário e responde
  `{ "message": "Sessão encerrada por segurança. Entre novamente." }`

### POST /auth/logout

Body: `{ "refreshToken": "..." }` → **204** sempre (mesmo se o token não existir).

### GET /auth/me

Header `Authorization: Bearer <accessToken>`.

- **200**: o objeto `user` de auth.
- **401**: `{ "message": "Não autenticado." }`

### POST /auth/forgot-password

Body: `{ "email": "..." }` → **204** sempre — nunca revela se o e-mail existe.
Internamente: se existir, gera token de reset (1h, uso único) e "envia" o e-mail (por ora: log).
Rate limited.

### POST /auth/reset-password

Body: `{ "token": "...", "password": "..." }`

- **204**: senha trocada; todas as sessões do usuário são revogadas (entra de novo com a senha nova).
- **422** validação: `{ "message": "...", "errors": { "password": "A senha precisa ter pelo menos 8 caracteres." } }`
- **422** token inválido/expirado/usado: `{ "message": "Link inválido.", "errors": { "token": "Código ausente ou inválido." } }`

### Tokens de acesso

- JWT de 15 minutos, enviado como `Bearer` no header `Authorization`.
- Rotas protegidas sem token válido → **401** `{ "message": "Não autenticado." }`

---

## Minha conta

Base: `/account` — autenticado. Aqui os campos são **snake_case** ⚠️ (diferente do user de auth).

### GET /account/profile

```json
{ "id": 1, "name": "...", "email": "...", "phone_number": null, "avatar_url": null }
```

### PUT /account/profile

Body: `{ "name", "email", "phone_number" }` (phone opcional/nullable)

- **200**: o perfil atualizado (mesmo formato do GET).
- **422**: nome vazio → `errors.name`; e-mail inválido ou **em uso por outro** → `errors.email`
  (`"Este e-mail já está em uso."`).

### POST /account/password

Body: `{ "current_password", "new_password" }`

- **204**: trocada. Sessões em outros dispositivos continuam (só a senha muda).
- **422**: `current_password` errada → `errors.current_password` = `"Senha atual incorreta."`;
  nova < 8 → `errors.new_password`.

---

## Recursos (CRUD) — o formato de todos

Exemplo com `customers`; vale para todo recurso do padrão.

| Rota | Permissão | Resposta |
|---|---|---|
| `GET /customers` (paginado) | `customers.view` | `{ data, meta }` |
| `GET /customers/:id` | `customers.view` | objeto ou 404 |
| `POST /customers` | `customers.create` | **201** com o objeto criado |
| `PUT /customers/:id` | `customers.update` | 200 com o objeto atualizado |
| `DELETE /customers/:id` | `customers.delete` | **204** |

- Sem token → 401; sem permissão → 403 `{ "message": "Você não tem permissão para esta ação." }`
- Campos controlados pela API (`id`, `created_at`, `updated_at`) são ignorados se vierem no body.
- `created_at` é preenchido na criação e **preservado** na edição.

### customers (o recurso de referência)

```json
{
  "id": 1,
  "full_name": "Ana Souza",
  "email": "ana@exemplo.com",
  "phone": null,
  "birth_date": "1990-03-15",
  "is_active": true,
  "created_at": "2026-01-10T12:00:00.000Z",
  "updated_at": "2026-01-10T12:00:00.000Z"
}
```

Validações de escrita (POST/PUT):

| Campo | Regra | Erro 422 |
|---|---|---|
| `full_name` | obrigatório | `full_name`: `"Informe o nome."` |
| `email` | válido e **único** (exceto o próprio na edição) | `email`: `"Informe um e-mail válido."` / `"Já existe um cliente com este e-mail."` |
| `birth_date` | `YYYY-MM-DD` quando presente | `birth_date` conforme validação |
| `is_active` | boolean, default `true` | — |

Busca (`search`): nome e e-mail. Ordenação permitida: `full_name`, `email`, `created_at`.

---

## Painel

### GET /dashboard/summary — autenticado

```json
{
  "revenue_cents": { "value": 123456, "change": 0.08 },
  "orders": { "value": 87, "change": -0.02 },
  "new_customers": { "value": 12, "change": 0.12 },
  "active_customers": { "value": 130, "change": -0.02 },
  "monthly": [ { "month": "2026-01", "revenue_cents": 123456, "orders": 87 } ]
}
```

`change` é a variação decimal frente ao mês anterior (0.08 = +8%). O template implementa com dados
reais simples dos recursos existentes; apps reais adaptam ao seu domínio.

---

## Saúde

### GET /health — público

`{ "status": "ok" }` — nada mais. Sem versão, sem dados de banco.

## O que o contrato NUNCA faz

- Nunca expõe hash de senha, tokens ou dados internos de usuários.
- Nunca responde coleções internas (`/users` não é rota pública de listagem — gestão de usuários,
  quando existir num app, será recurso próprio com permissões, sem hash algum).
- Nunca quebra compatibilidade sem mudar front e back juntos.
