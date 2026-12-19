# Engenharia de loop — backend

Como o agente executa o trabalho: ciclo implementar → verificar → corrigir, com separação entre
**quem cria** e **quem verifica**, estados terminais nomeados e memória em disco.

> **Leia este arquivo em todo comando.** Ele define o processo; as outras referências definem o conteúdo.
> Irmão do loop do frontend — mesma anatomia, mesmos estados. O que muda é o §5: **em vez do
> navegador, o verificador bate na API real com requisições HTTP**.

## 1. Anatomia do loop

Todo comando que produz código (`nova-api`, `recurso`, `atualizar`, `manutencao` e correções
oferecidas pelo `revisar`) roda neste formato:

```
┌─ CRIADOR (você, o agente principal) ──────────────────────────────┐
│ 1. implementa uma etapa                                           │
│ 2. roda npm run verify  (lint + typecheck + testes + build)       │
│ 3. falhou? corrige e repete (dentro do orçamento, ver §3)         │
└──────────────────────────┬────────────────────────────────────────┘
                           ↓ verify verde em todas as etapas
┌─ VERIFICADOR (subagente separado, contexto limpo) ────────────────┐
│ 1. lê o diff e o código novo, confere o checklist (§4)            │
│ 2. bate na API rodando de verdade com HTTP (§5)                   │
│ 3. NÃO corrige nada — devolve a lista de problemas                │
└──────────────────────────┬────────────────────────────────────────┘
                           ↓ problemas?
              criador corrige → verificador confere de novo
              (cada ida e volta conta 1 tentativa do orçamento)
```

### Regras do ciclo

- **Meta verificável antes de começar.** Antes de implementar, escreva para si o que significa
  "pronto" em termos objetivos (ex.: "`verify` verde + login/refresh/CRUD respondendo certo em
  probes HTTP reais"). Nunca termine por sensação.
- **Etapas pequenas.** Implemente e verifique em pedaços (um recurso por vez), não tudo de uma vez.
- **O verificador nunca corrige.** Quem escreve o código é generoso demais corrigindo a própria lição.
- **Problema velho no caminho**: se o loop encontrar problema que já existia na API (não causado
  pelo trabalho atual), **corrija junto** e registre no relatório e na memória.
- **Só ações externas param o loop para perguntar ao usuário**: criar repositório, push, database
  no Neon, DNS, deploy na VPS, e similares. Todo o resto o loop decide sozinho — inclusive impasses
  (§6) e exceções pontuais.

## 2. O verificador (subagente)

Use `run_subagent` com um contexto **limpo**: o verificador não sabe das intenções, só recebe fatos.
O prompt dele deve conter:

1. O objetivo do trabalho e os arquivos criados/alterados (ou o diff).
2. Onde estão as regras: esta skill (`architecture.md`, `api-contract.md`, `conventions.md`,
   `review-checklist.md`).
3. Como rodar a API (`npm run dev`, como apontar para a branch dev do Neon, usuários demo do seed).
4. A instrução explícita: **não corrija nada; apenas aponte problemas** com arquivo, linha,
   passo a passo para reproduzir (o comando curl/probe exato) e severidade
   (crítico / importante / sugestão).
5. O que ele deve testar com HTTP (§5).

O verificador precisa rodar comandos (`verify`, dev server, curl/scripts de probe) — mas instrua-o
a nunca editar o código. **Atenção**: probes de escrita (POST/PUT/DELETE) sujam a branch dev —
instrua o verificador a limpar o que criou ou usar dados claramente descartáveis (ex.: e-mails
`probe-...@teste.invalid` que ele mesmo apaga ao final).

## 3. Orçamento e regra de parada

- **5 tentativas** no total por comando (uma tentativa = um ciclo de correção depois de uma falha
  do `verify` ou de uma devolutiva do verificador).
- **Mesmo erro 2 vezes seguidas = TRAVADO.** Se a mesma falha aparece duas vezes, o agente está
  girando em círculo: pare imediatamente, mesmo que ainda haja tentativas.
- Ao esgotar ou travar: **não tente "só mais uma coisa"**. Termine no estado correto (§7) e conte
  ao usuário o que foi tentado.

## 4. O que o verificador confere no código

1. `npm run verify` verde (rodando ele mesmo, sem confiar no criador) — incluindo **todos os testes
   funcionais passando**, não só a maioria.
2. Checklist de `review-checklist.md` aplicado ao diff.
3. Regras que os testes não cobrem: camadas respeitadas (controller sem Lucid, service sem HTTP),
   comentários para iniciantes, mensagens em pt-BR, allowlist de ordenação, segredos fora do código.
4. Cobertura de testes do diff: todo endpoint novo/alterado tem teste funcional exercitando
   o caminho feliz **e** os erros do contrato (401/403/404/422 conforme o caso).

## 5. O que o verificador testa com HTTP (sempre a fundo)

Com a API rodando em dev (`npm run dev` apontada para a branch dev do Neon), usando curl ou um
script de probes — **requisições reais, não testes do Japa** (os testes o criador já rodou; aqui a
prova é independente):

- **Auth completo**: login certo/errado (mensagem exata), uso do access token, refresh com rotação
  (o refresh antigo tem que morrer), **reuso de refresh token revoga tudo** (depois do reuso,
  nem o refresh novo da cadeia funciona — porque todos foram revogados), logout, `/auth/me`.
- **CRUD do recurso mexido**: criar (e conferir o objeto retornado), listar com paginação
  (`meta` correto: page/perPage/total/totalPages), busca, ordenação asc/desc, ver um, editar
  (`created_at` preservado), excluir (204) e confirmar o 404 depois.
- **Erros do contrato**: 422 caindo no campo certo com mensagem em pt-BR; 401 sem token;
  403 com usuário sem permissão (login como viewer); formato exato dos corpos de erro.
- **Vazamentos**: resposta de login/user sem hash de senha; `/users` não existe como rota pública;
  `/health` responde só `{status:'ok'}`; erro proposital não vaza stack trace.
- **Datas**: campo só-data (ex.: `birth_date`) vai e volta como `YYYY-MM-DD` puro.
- **Comportamento sob edição concorrente simples**: e-mail duplicado na edição de outro registro
  respeita a exceção do próprio registro.

Adapte à mudança: um ajuste interno que não toca em endpoints dispensa probes de CRUD, mas nunca
o `verify` — e auth é sempre retestada quando qualquer middleware/rotas forem tocados.

## 6. Impasses

Se o verificador apontar algo e o criador acreditar que é intencional/correto:

1. **A regra escrita vence.** Se a skill ou o `AGENTS.md` da API cobre o caso, siga o que está escrito.
2. **Sem regra escrita, o verificador vence** por segurança: o criador corrige.
3. Se a correção revelar que a regra estava errada ou faltando, registre na memória da API e
   sugira ao usuário atualizar a skill (decisão documentada, não exceção silenciosa).

## 7. Estados terminais e relatório

| Estado | Quando |
|---|---|
| `sucesso` | verify verde + verificador sem pendências críticas/importantes |
| `bloqueado` | depende de ação externa (confirmação do usuário) ou de algo impossível sem input |
| `travado` | mesmo erro 2x seguidas |
| `esgotado` | orçamento de 5 tentativas usado |

**Relatório curto** (2 a 5 linhas): estado + o que foi entregue + números do loop + problemas
velhos corrigidos no caminho. Exemplo:

- `sucesso — recurso products criado; verify verde na 2ª tentativa; verificador achou 2 problemas nos probes (ordenação por coluna não permitida e 422 sem mensagem em pt-BR), ambos corrigidos.`

## 8. Memória da API (`.devin/decisions.md`)

Cada API tem um arquivo `.devin/decisions.md` (criado pelo `nova-api`). **Sempre**:

- **Antes** de trabalhar numa API, leia-o — ele tem o histórico que a conversa não tem.
- **Depois** de cada loop, acrescente uma entrada curta:

```markdown
## 2026-01-15 — recurso products
- sucesso; verify verde na 2ª tentativa; 2 problemas do verificador corrigidos.
- decisão: `price` em centavos como price_cents no banco/JSON (contrato de dinheiro).
- pendência: endpoint de categories ainda não existe; front usa mock.
```

Use-o também para pendências de manutenção e versões de padrão aplicadas.

## 9. Loop contínuo de manutenção

**Ao abrir uma API** para qualquer trabalho (antes de começar):

1. Checagem rápida: `npm outdated` (relevantes), `npm audit`, versão do padrão (`backend-standard`
   no `AGENTS.md` vs. a atual da skill) e pendências no `.devin/decisions.md`.
2. Se houver algo, avise em **2-3 linhas** e siga com o que o usuário pediu — não bloqueie.
   Nada de pendências: não mencione.

**Comando `manutencao`**: loop normal com este conteúdo:

- Atualizações **objetivas** (patch/minor sem breaking, `npm audit fix`) sem perguntar, validando
  com `verify` + probes.
- **Major ou breaking change**: liste o que muda e peça confirmação antes.
- Desvio de arquitetura encontrado: corrija como problema velho (§1) ou, se grande, proponha plano.

## 10. Limites honestos

- O loop melhora a confiança, mas **não substitui o usuário**: "sucesso" é verificação forte,
  não prova absoluta. Por isso a memória fica em disco e o relatório diz o que foi tentado.
- Verificador a fundo custa tokens e tempo. É o preço decidido pelo usuário; não economize
  pulando etapas sem avisá-lo.
- Probes de escrita em dev deixam lixo se o verificador não limpar — cobre a limpeza no prompt dele
  e, se sobrar algo, registre na memória.
