# Engenharia de loop

Como o agente executa o trabalho: ciclo implementar → verificar → corrigir, com separação entre
**quem cria** e **quem verifica**, estados terminais nomeados e memória em disco.

> **Leia este arquivo em todo comando.** Ele define o processo; as outras referências definem o conteúdo.

## 1. Anatomia do loop

Todo comando que produz código (`novo-app`, `modulo`, `atualizar`, `manutencao` e correções
oferecidas pelo `revisar`) roda neste formato:

```
┌─ CRIADOR (você, o agente principal) ──────────────────────────────┐
│ 1. implementa uma etapa                                           │
│ 2. roda npm run verify                                            │
│ 3. falhou? corrige e repete (dentro do orçamento, ver §3)         │
└──────────────────────────┬────────────────────────────────────────┘
                           ↓ verify verde em todas as etapas
┌─ VERIFICADOR (subagente separado, contexto limpo) ────────────────┐
│ 1. lê o diff e o código novo, confere o checklist (§4)            │
│ 2. testa a fundo no navegador (§5)                                │
│ 3. NÃO corrige nada — devolve a lista de problemas                │
└──────────────────────────┬────────────────────────────────────────┘
                           ↓ problemas?
              criador corrige → verificador confere de novo
              (cada ida e volta conta 1 tentativa do orçamento)
```

### Regras do ciclo

- **Meta verificável antes de começar.** Antes de implementar, escreva para si o que significa
  "pronto" em termos objetivos (ex.: "`verify` verde + criar/editar/excluir funcionando no
  navegador em mobile e desktop"). Nunca termine por sensação.
- **Etapas pequenas.** Implemente e verifique em pedaços (ex.: um módulo por vez), não o trabalho
  inteiro de uma vez.
- **O verificador nunca corrige.** A separação criador/verificador é o coração do loop:
  quem escreve o código é generoso demais corrigindo a própria lição.
- **Problema velho no caminho**: se o loop encontrar problema que já existia no app (não causado
  pelo trabalho atual), **corrija junto** e registre no relatório e na memória do app.
- **Só ações externas param o loop para perguntar ao usuário**: criar repositório, push, projeto
  ou deploy na Vercel, banco de dados, e similares. Todo o resto o loop decide sozinho —
  inclusive impasses (§6) e exceções pontuais.

## 2. O verificador (subagente)

Use `run_subagent` com um contexto **limpo**: o verificador não sabe das intenções, só recebe
fatos. O prompt dele deve conter:

1. O objetivo do trabalho e os arquivos criados/alterados (ou o diff).
2. Onde estão as regras: esta skill (`architecture.md`, `conventions.md`, `review-checklist.md`)
   e o `scripts/check-architecture.mjs` do app.
3. Como rodar o app (`npm run dev`, usuários de demonstração do `mock-server`).
4. A instrução explícita: **não corrija nada; apenas aponte problemas** com arquivo, linha,
   passo a passo para reproduzir e severidade (crítico / importante / sugestão).
5. O que ele deve testar no navegador (§5).

O verificador precisa rodar comandos (`verify`, dev server) e usar o navegador — mas instrua-o
a nunca editar o código.

## 3. Orçamento e regra de parada

- **5 tentativas** no total por comando (uma tentativa = um ciclo de correção depois de uma
  falha do `verify` ou de uma devolutiva do verificador).
- **Mesmo erro 2 vezes seguidas = TRAVADO.** Se a mesma falha (mesmo arquivo/linha, mesmo erro
  de navegador) aparece duas vezes, o agente está girando em círculo: pare imediatamente, mesmo
  que ainda haja tentativas.
- Ao esgotar ou travar: **não tente "só mais uma coisa"**. Termine no estado correto (§7) e
  conte ao usuário o que foi tentado.

## 4. O que o verificador confere no código

1. `npm run verify` verde (rodando ele mesmo, sem confiar no criador).
2. Checklist de `review-checklist.md` aplicado ao diff.
3. Regras de arquitetura que o script não cobre: fronteiras entre camadas, DTO fora do lugar,
   regra de negócio em componente, comentários para iniciantes, textos em pt-BR.
4. `// architecture-ignore` novos: cada um precisa de motivo legítimo.

## 5. O que o verificador testa no navegador (sempre a fundo)

Com Chrome DevTools MCP (ou navegador disponível), em **mobile (~360 px) e desktop (~1440 px)**:

- **Fluxos completos**: o caminho principal de cada tela nova/alterada.
- **Casos de erro**: validação de formulário, erro 422 do servidor caindo no campo certo,
  erro genérico virando toast.
- **Proteções**: aviso de alterações não salvas; confirmação antes de excluir; permissões
  (esconder botões, "Acesso negado" em rota proibida).
- **Estados**: skeleton na primeira carga, recarga sem piscar, lista vazia.
- **Estrutura**: 404 dentro do layout, navegação, tema claro/escuro, título da aba.
- **Console limpo**: nenhum erro no console ao final (avisos esperados de respostas 4xx/5xx
  provocadas nos testes não contam).
- **Acessibilidade**: Lighthouse ≥ 90 nas telas novas/alteradas.

Adapte à mudança: um ajuste que não toca em telas dispensa a parte visual, mas nunca o `verify`.

## 6. Impasses

Se o verificador apontar algo e o criador acreditar que é intencional/correto:

1. **A regra escrita vence.** Se a skill ou o `AGENTS.md` do app cobre o caso, siga o que está escrito.
2. **Sem regra escrita, o verificador vence** por segurança: o criador corrige.
3. Se a correção revelar que a regra estava errada ou faltando, registre na memória do app e
   sugira ao usuário atualizar a skill (isso vira decisão documentada, não exceção silenciosa).

## 7. Estados terminais e relatório

Todo loop termina num estado nomeado:

| Estado | Quando |
|---|---|
| `sucesso` | verify verde + verificador sem pendências críticas/importantes |
| `bloqueado` | depende de ação externa (confirmação do usuário) ou de algo impossível sem input |
| `travado` | mesmo erro 2x seguidas |
| `esgotado` | orçamento de 5 tentativas usado |

**Relatório curto** (2 a 5 linhas): estado + o que foi entregue + números do loop + problemas
velhos corrigidos no caminho. Exemplos:

- `sucesso — módulo products criado; verify verde na 2ª tentativa; verificador achou 3 problemas, todos corrigidos; aproveitei e corrigi o tooltip em inglês que já existia na sidebar.`
- `travado — o erro X em customersApi.ts voltou 2x depois de 2 correções diferentes. Tentei A e B. Preciso que você decida C.`

## 8. Memória do app (`.devin/decisions.md`)

Cada app tem um arquivo `.devin/decisions.md` (criado pelo `novo-app`). **Sempre**:

- **Antes** de trabalhar num app, leia-o — ele tem o histórico que a conversa não tem.
- **Depois** de cada loop, acrescente uma entrada curta:

```markdown
## 2026-12-19 — modulo products
- sucesso; verify verde na 2ª tentativa; 3 problemas do verificador corrigidos.
- decisão: campo `price` tratado em centavos como `priceCents` (API manda reais).
- problema velho corrigido: tooltip da sidebar em inglês.
- pendência: backend ainda não tem endpoint de categorias; mock cobre por ora.
```

Use-o também para pendências de manutenção registradas e versões de padrão aplicadas.

## 9. Loop contínuo de manutenção

**Ao abrir um app** para qualquer trabalho (antes de começar):

1. Rode uma checagem rápida: `npm outdated` (relevantes), `npm audit`, versão do padrão
   (`frontend-standard` no `AGENTS.md` vs. a atual da skill) e pendências no `.devin/decisions.md`.
2. Se houver algo, avise em **2-3 linhas** e siga com o que o usuário pediu — não bloqueie.
   Nada de pendências: não mencione.

**Comando `manutencao`** (quando o usuário pedir): rode um loop normal com este conteúdo:

- Atualizações **objetivas** (patch/minor sem breaking change, `npm audit fix`) podem ser
  aplicadas sem perguntar, validando com `verify` e navegador.
- **Major ou breaking change**: liste o que muda e peça confirmação antes.
- Desvio de arquitetura encontrado: corrija como problema velho (§1) ou, se for grande,
  proponha um plano.

## 10. Limites honestos

- O loop melhora a confiança, mas **não substitui o usuário**: "sucesso" é uma afirmação
  verificada, não uma prova absoluta. Por isso a memória fica em disco e o relatório diz o que
  foi tentado — para o usuário poder conferir.
- Verificador a fundo custa tokens e tempo. É o preço decidido pelo usuário; não economize
  pulando etapas sem avisá-lo.
