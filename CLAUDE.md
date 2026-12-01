# Contexto do projeto — Quiz Focus Invest (Operações Estruturadas)

> Este arquivo dá contexto ao Claude Code em qualquer máquina. Leia antes de editar.

## O que é

Quiz interativo de qualificação de leads para a campanha de operações estruturadas da
Focus Invest (assessoria credenciada XP; porta-voz André Momberger). O lead responde
9 perguntas; se qualificado (patrimônio ≥ R$ 100 mil), informa nome/WhatsApp/e-mail
(todos obrigatórios, com consentimento LGPD) e recebe uma análise personalizada
(`relatorio.html`) na tela + PDF + WhatsApp do time (5551 95107857).

- **Repositório:** https://github.com/ayrton6147-cell/focus-estruturadas
- **Preview (GitHub Pages, só revisão):** https://ayrton6147-cell.github.io/focus-estruturadas/
- **Destino final:** servidor da Focus (Hostinger/WordPress), como subpasta — ver `EMBED.md`

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | O quiz (entrada; auto-contido: HTML+CSS+JS) |
| `relatorio.html` | Análise entregue ao lead qualificado (PDF via `window.print`) |
| `agendamento.html` | **Protótipo** — fora do fluxo; aguarda agenda real (Calendly/RD). Não linkar. |
| `assets/` | Logo Focus (usar `logo-focus-large.png` no rodapé) |
| `EMBED.md` | Publicação no servidor Focus + embed iframe + integração RD Station |

## Identidade visual (decisão do André/Focus)

Navy `#123245` (vars: --nv `#0e2733`, --nv2 `#123245`), dourado `#bfa174`
(claro `#d8c39c`, escuro `#8f7748`), branco, fonte **Poppins**. Estilo sofisticado,
institucional, minimalista — referência: focusinvestimentos.com/calculadoradeaposentadoria.
**Sem logo no topo** (só no rodapé, grande). **Pouco texto** (pedido explícito do André).

## Regras de negócio (não mudar sem o Matheus)

- **Gate:** só patrimônio ≥ R$ 100 mil é qualificado → captura + análise. Faixas T1 (reunião André, ago/2026): `<100k / 100k–500k / 500k–1M / >1M` (corte = índice 0). capBase `[0,3,4,4]`.
- **9 toques:** T0 dor · TG objetivo (ganho/renda/sucessão/proteção) · T1 patrimônio · T2 experiência · T3 assessor · T4 alocável · T5 **horário de contato** (não é mais "quando começar") · T6/T7 crença.
- **Intenção** (peso 0,40 no score) agora vem da **T7** (`intVal()`), não do timing — o timing virou horário de contato operacional.
- **Desqualificado:** mensagem honesta + diagnóstico breve + vídeo. SEM captura de WhatsApp.
- **Abaixo de R$ 100k:** opt-in de nutrição (só e-mail + consentimento) para todos — evento separado.
- **Captura:** nome, WhatsApp E e-mail obrigatórios + checkbox LGPD (curto, 2 frases).
- Navegação **manual** (Voltar/Avançar) — o André NÃO quer auto-avanço nem toasts sobre as questões.
- Telefone normalizado para E.164 (`+55DDDNÚMERO`) antes de sair do quiz.

## Compliance (inegociável — CVM 178/23)

- NUNCA prometer retorno, "risco zero" real, ou o André pessoalmente ("o time da Focus").
- Casos reais (Banco do Brasil, Vale, Americanas) só em **faixas qualitativas**
  ("mais de 90%", "boa parte da alta") no pretérito + disclaimer. Sem números de preço.
- Linguagem condicional: "no vencimento, conforme os parâmetros, sujeito ao risco de crédito do emissor".
- Rodapé institucional obrigatório (CNPJ 08.924.617/0001-05, texto CVM/XP completo) em todas as páginas.
- Rótulo "Material publicitário e educativo — não constitui recomendação" nos resultados.

## Integração RD Station (pendente — hook pronto)

`captureLead(payload)` em `index.html` é o ponto único: dispara `CustomEvent focus:lead`
+ `dataLayer` push. Origens: `quiz_estruturadas` (lead qualificado) e
`quiz_estruturadas_nutricao` (abaixo de R$ 100k). Eventos de funil: `focus_start`,
`focus_step`, `focus_qualificado`, `focus_desqualificado`. Ver `EMBED.md`.

## Como trabalhar

- Site estático puro — sem build. Testar: `python -m http.server 8753` na pasta e abrir
  `http://localhost:8753/` (há `.claude/launch.json` no diretório pai com esse server).
- Publicar: `git add -A && git commit && git push` (Pages atualiza sozinho; às vezes a fila demora).
- Após mudanças, atualizar o zip de entrega: comprimir os HTML + assets + docs
  (o Matheus usa `Downloads/focus-quiz-estruturadas.zip` para subir no servidor da Focus).

## Backlog conhecido

1. Integração real do RD Station no `captureLead()` (falta token/webhook da Focus).
2. `agendamento.html`: plugar agenda real (Calendly/RD) — decisão já tomada, etapa futura.
3. Unificar config duplicada quiz↔relatório (`config.js`) quando o RD entrar.
4. Camada de resiliência de leads (retry/fila offline) junto com a integração.
5. Sign-off final do compliance da Focus sobre a copy antes da divulgação.

## Histórico de decisões (resumo)

- Quiz v2 com painel multi-agente (gancho emocional, scoring multifator, arquétipos,
  captura invertida com teaser sob blur).
- Reunião com André (jul/2026): menos texto; sem toasts sobre as questões; sem citação
  fixa no topo; LGPD curto; navegação manual; nome obrigatório.
- Auditoria 10/10: XSS corrigido (esc() no relatorio), claims absolutos removidos,
  acessibilidade WCAG (radiogroup/aria/foco), persistência em sessionStorage,
  PII fora de querystring.
