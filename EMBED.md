# Como publicar e integrar o quiz na Focus Invest

Quiz interativo de operações estruturadas que, ao final, gera uma **análise
aprofundada e personalizada** para o lead (relatório na tela + PDF + WhatsApp).
Site estático (HTML/CSS/JS puro, sem build).

## Arquivos

| Arquivo | Papel |
|---------|-------|
| `index.html` | **O quiz** — página de entrada (o link é este) |
| `relatorio.html` | Análise aprofundada entregue ao lead (aberta pelo quiz) |
| `assets/logo-focus.png` | Logo (branco, para fundo escuro) |
| `agendamento.html` | Fluxo de agendamento (preservado, fora do fluxo principal) |

## 1. Publicar no servidor da Focus

Suba a pasta inteira para o servidor (ex.: `https://focusinvestimentos.com/quiz-estruturadas/`).
Como o entry é `index.html`, o link direto já abre o quiz:

```
https://focusinvestimentos.com/quiz-estruturadas/
```

## 2. Embutir numa Landing Page (Elementor / WordPress)

Widget **HTML**, com auto-resize (o quiz reporta a altura ao container):

```html
<div style="max-width:680px;margin:0 auto;">
  <iframe id="focusQuiz"
    src="https://focusinvestimentos.com/quiz-estruturadas/"
    style="width:100%;border:0;display:block;min-height:640px;overflow:hidden;background:transparent;"
    scrolling="no" loading="lazy" title="Quiz — Operações Estruturadas Focus"></iframe>
</div>
<script>
(function(){
  var f=document.getElementById('focusQuiz');
  window.addEventListener('message',function(e){
    if(e.data && e.data.focusFunil==='height' && e.data.height){ f.style.height=(e.data.height+10)+'px'; }
  });
})();
</script>
```
> Ajuste a verificação de origem (`e.origin`) para o domínio final, por segurança.

**Segurança do postMessage (produção):** por padrão o quiz envia a altura para `*`.
Para restringir ao domínio da Focus, adicione no `<head>` do `index.html` antes de publicar:
```html
<meta name="focus-parent-origin" content="https://focusinvestimentos.com">
```
Assim a mensagem de altura só é entregue à página pai nesse domínio.

## 3. Integrar com o RD Station (CRM)

Quando o lead é capturado (após o consentimento LGPD), o quiz chama uma única
função **`captureLead(payload)`** e dispara:
- um evento DOM `focus:lead` (`window.addEventListener('focus:lead', ...)`)
- um push no `window.dataLayer` (`event: 'focus_lead'`) para GTM

O `payload` já vem pronto:

```json
{
  "nome": "...", "whatsapp": "+5551999999999", "email": "...", "consentimento_lgpd": true,
  "perfil": "prioritario|qualificado|aquecendo|construcao",
  "arquetipo": "O Construtor Protegido",
  "dor": "protecao", "objetivo": "Proteção", "score": 92,
  "ticket": "R$ 150–500 mil", "horario_contato": "De manhã",
  "patrimonio": "R$ 100–500 mil", "origem": "quiz_estruturadas"
}
```

- `objetivo`: Ganho de capital · Renda passiva · Sucessão patrimonial · Proteção
- `horario_contato`: De manhã · De tarde · De noite · A combinar
- `patrimonio`: Menos de R$ 100 mil · R$ 100–500 mil · R$ 500 mil–1 mi · Acima de R$ 1 mi

**Nutrição (abaixo de R$ 100 mil):** o lead pode deixar só o e-mail. O evento usa
`origem: "quiz_estruturadas_nutricao"` e `perfil: "nutricao"`, com nome e WhatsApp
vazios e sem `horario_contato`. Trate como lista de conteúdo, não como lead comercial.

Para conectar o RD Station, edite **um único ponto** em `index.html` — a função
`captureLead()` (bloco comentado "PONTO DE INTEGRAÇÃO — CRM / RD STATION"). Opções:
- **RD Station Conversions API / Forms** (recomendado) — envie o `payload`.
- **Webhook** (`fetch('SEU_WEBHOOK_RD', {method:'POST', body: JSON.stringify(payload)})`).
- **GTM** — capture o evento `focus_lead` do dataLayer e dispare a tag do RD.

O RD Station passa então a ser a fonte de verdade e pode automatizar o envio da
análise ao WhatsApp do lead.

## Atualizar depois
Edite os arquivos e re-suba para o servidor (ou `git push`, se em Pages).
