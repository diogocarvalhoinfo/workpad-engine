# Design tokens

Os valores visuais do projeto: o nome e o valor de cada token.

Nenhum componente usa uma cor, um espaço ou um tamanho literal: usa um token. O `validate.sh` compara estas tabelas com o código.

## 1. Cores

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--color-background` | `#f4f3f0` | `#121212` | O fundo da página |
| `--color-card` | `#fff` | `#1e1e1e` | O fundo dos cards, dos modais e dos campos em foco |
| `--color-border` | `rgb(221 220 216 / 50.1961%)` | `rgb(51 51 51 / 50.1961%)` | A borda dos cards e dos campos |
| `--color-border-strong` | `rgb(181 179 174 / 50.1961%)` | `rgb(85 85 85 / 50.1961%)` | A borda dos controles desativados e a barra de rolagem |
| `--color-foreground` | `#1a1917` | `#e4e4e4` | O texto principal |
| `--color-muted-foreground` | `#6b6a66` | `#9a9a9a` | O texto secundário, as dicas e os placeholders |
| `--color-primary` | `#666` | — | A cor principal, do `TOKEN_MAIN_COLOR`, igual nos dois temas |
| `--color-primary-foreground` | `#fff` | — | O texto sobre a cor principal; o JavaScript escolhe o de maior contraste |
| `--color-primary-hover` | `color-mix(in srgb, var(--color-primary) 90%, var(--color-foreground))` | — | A cor principal ao passar o mouse |
| `--color-ring` | `color-mix(in srgb, var(--color-primary) 85%, var(--color-foreground))` | `var(--color-primary)` | O contorno do foco do teclado |
| `--color-swatch-hover` | `color-mix(in srgb, var(--color-foreground) 30%, transparent)` | — | O anel da cor sob o mouse, na paleta do editor |
| `--color-success-background` | `#eaf3de` | `rgb(34 197 94 / 8%)` | O fundo de uma mensagem de sucesso |
| `--color-success-border` | `#639922` | `#4d7a18` | A borda de uma mensagem de sucesso |
| `--color-drop-placeholder` | `color-mix(in srgb, var(--color-foreground) 5%, transparent)` | — | O lugar onde um atalho arrastado vai cair |
| `--color-drop-placeholder-border` | `color-mix(in srgb, var(--color-foreground) 8%, transparent)` | — | A borda desse lugar |
| `--color-success-foreground` | `#27500a` | `#86d84f` | O texto de uma mensagem de sucesso |
| `--color-destructive-background` | `#fcebeb` | `rgb(239 68 68 / 8%)` | O fundo de uma mensagem de erro |
| `--color-destructive-border` | `#a32d2d` | `#8a2424` | A borda de uma mensagem de erro |
| `--color-destructive-foreground` | `#501313` | `#ff8c8c` | O texto de uma mensagem de erro |
| `--color-warning-background` | `#faeeda` | `rgb(234 179 8 / 8%)` | O fundo de um aviso |
| `--color-warning-border` | `#ba7517` | `#9c6214` | A borda de um aviso |
| `--color-warning-foreground` | `#412402` | `#ecc680` | O texto de um aviso |
| `--color-white` | `#fff` | — | O texto branco dos botões nos estados |
| `--color-red-400` | `#f87171` | — | O vermelho da paleta do editor |
| `--color-orange-500` | `#f97316` | — | O laranja da paleta do editor |
| `--color-blue-500` | `#3b82f6` | — | O azul da paleta do editor |
| `--color-purple-500` | `#a855f7` | — | O roxo da paleta do editor |
| `--color-annotation-black` | `#1a1a1a` | — | O preto da paleta do editor |
| `--color-annotation-white` | `#f0f0f0` | — | O branco da paleta do editor |
| `--color-editor-highlight` | `#ffe066` | — | O realce de texto do editor |
| `--color-swatch-border` | `rgb(120 120 120 / 50%)` | — | A borda do preto e do branco da paleta do editor, como no capture-engine |
| `--color-green-500` | `#22c55e` | — | O ponto verde do gateway e do histórico |
| `--color-red-500` | `#ef4444` | — | O ponto vermelho do gateway e do histórico |
| `--color-yellow-500` | `#eab308` | — | O botão no aviso, o ponto amarelo e o botão do Modo Teste |
| `--color-yellow-950` | `#422006` | — | O texto escuro sobre o amarelo do aviso e o ícone do Modo Teste |
| `--color-red-600` | `#dc2626` | — | O fundo do botão no erro |
| `--color-success` | `#16a34a` | — | O fundo do botão no sucesso, com o texto branco a 3,30:1 (D-0002 do `AGENTS.md`) |
| `--color-title-start` | `inherit` | — | A cor da primeira parte do nome; o `TOKEN_TITLE_START_COLOR` a troca |
| `--color-title-accent` | `var(--color-primary)` | — | A cor da segunda parte do nome; o `TOKEN_TITLE_ACCENT_COLOR` a troca |
| `--color-title-end` | `inherit` | — | A cor da última parte do nome; o `TOKEN_TITLE_END_COLOR` a troca |

O tema escuro liga pela classe `dark` no `<html>`; o bloco `html.dark` só redefine os tokens com valor na coluna "Escuro".

## 2. Tipografia

| Token | Valor | Uso |
|---|---|---|
| `--font-sans` | `-apple-system, blinkmacsystemfont, 'Segoe UI', 'Noto Sans', helvetica, arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji'` | A pilha de fontes do sistema, a mesma do GitHub e do capture-engine |
| `--font-mono` | `consolas, monaco, 'Courier New', monospace` | O código HEX das cores, o modelo do bloco de notas no Visual Builder e o código da página da configuração |
| `--text-micro` | `0.625rem` | O rodapé (10 px) |
| `--text-caption` | `0.6875rem` | Os rótulos, a prévia do endereço do SMS e a hora do histórico (11 px) |
| `--text-xs` | `0.75rem` | Os chips, as dicas e o estado do gateway (12 px) |
| `--text-control` | `0.8125rem` | Os campos pequenos do Visual Builder e o histórico (13 px) |
| `--text-sm` | `0.875rem` | O texto da página, do aviso do bloco de notas e dos botões (14 px) |
| `--text-base` | `1rem` | O título do aviso e do histórico, e o nome e o título dos cards nas telas estreitas (16 px) |
| `--text-lg` | `1.125rem` | O nome e o título dos cards em um degrau das telas menores (18 px) |
| `--text-xl` | `1.25rem` | O título dos cards e do Visual Builder, e o nome na barra do topo (20 px) |
| `--font-weight-normal` | `400` | O peso normal, quando uma regra o volta ao padrão |
| `--font-weight-medium` | `500` | Os chips e as dicas |
| `--font-weight-semibold` | `600` | Os títulos, os rótulos e os botões |
| `--font-weight-bold` | `700` | Os destaques em negrito |
| `--leading-compact` | `1.2` | O título dos cards |
| `--leading-label` | `1.3` | O nome dos atalhos e a prévia do endereço do SMS |
| `--leading-description` | `1.4` | As descrições do Visual Builder e da exportação |
| `--leading-normal` | `1.5` | O texto do aviso, a prévia do ticket e os campos de texto do Visual Builder |
| `--leading-reading` | `1.6` | O texto formatado dos atalhos |
| `--leading-document` | `1.7` | O texto da página da configuração |
| `--tracking-title` | `-0.2px` | Os títulos e o nome na barra do topo |
| `--tracking-button` | `0.3px` | O botão da "Situação do Ticket" |
| `--tracking-field-label` | `0.5px` | Os rótulos da edição de um atalho |
| `--tracking-label` | `0.7px` | Os rótulos em maiúsculas dos campos |
| `--tracking-footer` | `0.8px` | O rodapé |

## 3. Espaço, zoom e foco

| Token | Valor | Uso |
|---|---|---|
| `--focus-width` | `2px` | A espessura do contorno do foco |
| `--focus-offset` | `2px` | O afastamento do contorno do foco |
| `--spacing` | `0.25rem` | A unidade de espaço: cada espaço é `calc(var(--spacing) * n)` |
| `--app-zoom` | `1` | O zoom das telas largas; as media queries o sobem até 1,25 a partir de `140rem` |

## 4. Raios

| Token | Valor | Uso |
|---|---|---|
| `--radius-swatch` | `3px` | Os cantos das cores da paleta do editor |
| `--radius-xs` | `2px` | Os cantos mínimos |
| `--radius-circle` | `50%` | Os pontos e os círculos |
| `--radius-full` | `calc(infinity * 1px)` | As pílulas e os interruptores |
| `--radius-sm` | `4px` | Os botões da barra do editor e a paleta de links |
| `--radius-md` | `6px` | Os campos pequenos, o botão de voltar e o histórico |
| `--radius-lg` | `8px` | Os cards, os campos e os botões |
| `--radius-xl` | `12px` | Os modais e as caixas dos ícones |

## 5. Sombras

| Token | Valor | Uso |
|---|---|---|
| `--shadow-swatch` | `0 2px 4px rgb(0 0 0 / 15%)` | A sombra das cores da paleta do editor |
| `--shadow-control` | `0 2px 4px rgb(0 0 0 / 20%)` | A bolinha dos interruptores |
| `--shadow-settings` | `0 10px 25px rgb(0 0 0 / 20%)` | A sombra do Visual Builder |
| `--shadow-dragging` | `0 12px 30px rgb(0 0 0 / 35%)` | A sombra do atalho arrastado |
| `--shadow-popover` | `0 4px 16px rgb(0 0 0 / 50%)` | A sombra das paletas e dos menus do editor |
| `--shadow-floating` | `0 4px 12px rgb(0 0 0 / 30%)` | O botão de editar a prévia do texto |
| `--shadow-modal` | `0 10px 40px rgb(0 0 0 / 50%)` | A sombra dos modais |

## 6. Camadas

| Token | Valor | Uso |
|---|---|---|
| `--z-notepad-backdrop` | `1` | Local: o realce atrás do texto do bloco de notas |
| `--z-notepad-input` | `2` | Local: o texto do bloco de notas, sobre o realce |
| `--z-input-check` | `3` | Local: o ✓ dentro de um campo |
| `--z-dragging` | `2` | Local: o atalho arrastado, por cima dos outros |
| `--z-modal-close` | `1` | Local: o ✕ de um modal, sobre o conteúdo dele |
| `--z-modal` | `1055` | Os modais (escala do Bootstrap) |
| `--z-popover` | `1070` | As paletas e os menus do editor (escala do Bootstrap) |
| `--z-toast` | `1090` | O tooltip dos botões (escala do Bootstrap) |

As camadas marcadas como locais valem só dentro do próprio componente.

## 7. Durações

| Token | Valor | Uso |
|---|---|---|
| `--duration-fast-02` | `110ms` | A cor dos botões principais ao passar o mouse |
| `--duration-moderate-01` | `150ms` | As trocas de cor dos campos e dos controles |
| `--duration-moderate-02` | `240ms` | As cores da paleta e o aparecer das dicas e do ✓ |
| `--duration-slow-01` | `400ms` | O tremor de um campo inválido (`shake`) |
| `--duration-slow-02` | `700ms` | O giro do indicador de carregamento (`spin`) |
| `--duration-pulse` | `1.2s` | O pulso do ponto do gateway em verificação (`pulse`) |
| `--ease-emphasized` | `cubic-bezier(0.2, 0, 0, 1)` | O deslize dos atalhos durante o arrasto |

As animações são `fade-in-tab`, `pulse`, `shake` e `spin`. Elas animam só o `transform` e a `opacity`.

## 8. Tokens do Quine (`TOKEN_*`)

Os valores que o Visual Builder configura e que o export grava, no início do `core-script`. Os do gateway e do ticket só se editam no Motor, e as cópias os levam gravados.

### Interface

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_MAIN_COLOR` | `string` | `'#666666'` | `cfg-cor-principal` | A cor principal, igual nos dois temas |
| `TOKEN_ACCENT_FG_OVERRIDE` | `string` | `''` | `cfg-cor-fg` | O texto sobre a cor principal; vazio, vale o de maior contraste |
| `TOKEN_TITLE_START` | `string` | `'Workpad '` | `cfg-title-start` | A primeira parte do nome, na barra do topo |
| `TOKEN_TITLE_ACCENT` | `string` | `'Engine'` | `cfg-title-accent` | A segunda parte do nome, mais leve e a 50% |
| `TOKEN_TITLE_END` | `string` | `''` | `cfg-title-end` | A última parte do nome |
| `TOKEN_TITLE_START_COLOR` | `string` | `''` | `cfg-cor-tstart` | A cor da primeira parte; vazio, vale o `--color-foreground` |
| `TOKEN_TITLE_ACCENT_COLOR` | `string` | `''` | `cfg-cor-taccent` | A cor da segunda parte; vazio, vale a do nome |
| `TOKEN_TITLE_END_COLOR` | `string` | `''` | `cfg-cor-tend` | A cor da última parte; vazio, vale o `--color-foreground` |
| `TOKEN_PORTAL_LINK` | `string` | `'#'` | o `href` do `btn-portal-link` | O endereço do botão do portal, no card dos atalhos |
| `TOKEN_FOOTER_TEXT` | `string` | `'© {year} Workpad Engine · Diogo Carvalho'` | `cfg-footer-text` | O rodapé, em maiúsculas pelo CSS; `{year}` vira o ano corrente |

### Cards

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_SHOW_CARD_1` | `boolean` | `true` | `cfg-card-1` | Mostra o "Bloco de Notas" |
| `TOKEN_SHOW_CARD_2` | `boolean` | `false` | `cfg-card-2` | Mostra o "Envio por SMS" |
| `TOKEN_SHOW_CARD_3` | `boolean` | `true` | `cfg-card-3` | Mostra os "Links úteis" |
| `TOKEN_SHOW_TICKET_STATUS` | `boolean` | `false` | `cfg-ticket-status` | Mostra a "Situação do Ticket", no card dos atalhos |
| `TOKEN_CARD_1_TITLE` | `string` | `''` | `cfg-card-1-title` | O título do "Bloco de Notas"; vazio, o texto padrão |
| `TOKEN_CARD_2_TITLE` | `string` | `''` | `cfg-card-2-title` | O título do "Envio por SMS"; vazio, o texto padrão |
| `TOKEN_CARD_3_TITLE` | `string` | `''` | `cfg-card-3-title` | O título dos "Links úteis"; vazio, o texto padrão |
| `TOKEN_CONSENT_TITLE` | `string` | `''` | `cfg-consent-title` | O título do aviso "Antes de começar"; vazio, o texto padrão |
| `TOKEN_CONSENT_TEXT` | `string` | `''` | `cfg-consent-text` | O texto do aviso; vazio, o texto padrão |
| `TOKEN_CONSENT_CHECK` | `string` | `''` | `cfg-consent-check` | A confirmação do aviso; vazio, o texto padrão |
| `TOKEN_CONSENT_BUTTON` | `string` | `''` | `cfg-consent-button` | O botão do aviso; vazio, o texto padrão |
| `TOKEN_TICKET_LABEL` | `string` | `''` | `cfg-ticket-label` | O rótulo da "Situação do Ticket"; vazio, o texto padrão |
| `TOKEN_TICKET_PLACEHOLDER` | `string` | `''` | `cfg-ticket-placeholder` | O exemplo no campo do número do ticket; vazio, o texto padrão |
| `TOKEN_TICKET_BUTTON` | `string` | `''` | `cfg-ticket-button` | O botão que abre o ticket; vazio, o texto padrão |

### Telefone

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_PHONE_FORMAT` | `string` | `'ambos'` | `cfg-chips-format` | `'local'`: sem `+`; `'intl'`: com ou sem `+`; `'ambos'`: os dois |
| `TOKEN_PHONE_LEN_LOCAL` | `number` | `9` | `cfg-phone-local` | Os dígitos do número local; abaixo de 1, vale o padrão |
| `TOKEN_PHONE_LEN_INTL` | `number` | `12` | `cfg-phone-intl` | Os dígitos do número internacional, sem contar o `+`; abaixo de 1, vale o padrão |

### Password e modo livre

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_PW_MIN_LENGTH` | `number` | `12` | `cfg-pw-len` | O comprimento mínimo; abaixo de 4, vale o padrão |
| `TOKEN_PW_REQUIRE_UPPERCASE` | `boolean` | `true` | `cfg-pw-up` | Pede uma letra maiúscula |
| `TOKEN_PW_REQUIRE_NUMBER` | `boolean` | `true` | `cfg-pw-num` | Pede um número |
| `TOKEN_PW_REQUIRE_SPECIAL` | `boolean` | `true` | `cfg-pw-esp` | Pede um caractere especial |
| `TOKEN_FREE_MODE_ACTIVE` | `boolean` | `true` | `cfg-modo-livre` | Mostra o cadeado, que troca o modelo pelo texto livre |
| `TOKEN_FREE_MODE_DEFAULT` | `boolean` | `true` | `cfg-modo-livre-padrao` | Com o modo livre ligado, o SMS abre nele |

### Bloco de notas

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_REQUIRE_CONSENT` | `boolean` | `false` | `cfg-np-cons` | Pede a confirmação do ticket aberto; o texto fica no HTML |
| `TOKEN_NOTEPAD_SHOW_TITLE_SOLUTION` | `boolean` | `false` | `cfg-np-tit` | Mostra os campos "Título" e "Solução"; não vale com a área de rascunho |
| `TOKEN_NOTEPAD_EDITABLE` | `boolean` | `true` | `cfg-np-edit` | Deixa editar o bloco de notas |
| `TOKEN_NOTEPAD_TEMPLATE` | `string` | `"Nome: \nDepartamento: \nTelefone: \nProblema: \nResolução: "` | `cfg-np-tpl` | O modelo, entre aspas duplas, com `\n` nas quebras de linha |
| `TOKEN_NOTEPAD_SHOW_SCRATCHPAD` | `boolean` | `false` | `cfg-np-scratch` | Mostra a área de rascunho embaixo; não vale com "Título" e "Solução" |

### Gateway SMS (só no Motor, na aba Password)

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_SMS_BASE_URL` | `string` | `'https://api.exemplo.invalid/sms'` | `cfg-sms-url` | O endereço do envio, que recebe `?Numero=…&Mensagem=…` |
| `TOKEN_SMS_CHECK_URL` | `string` | `'https://api.exemplo.invalid/ping'` | `cfg-sms-check` | O endereço da verificação, pedido ao abrir a página |
| `TOKEN_SMS_TEMPLATE` | `string` | `'A sua password temporária é: '` | `cfg-sms-template` | O texto antes da password |
| `TOKEN_STRIP_ACCENTS` | `boolean` | `false` | `cfg-strip-accents` | Tira os acentos da mensagem antes do envio |
| `TOKEN_SMS_TIMEOUT_MS` | `number` | `8000` | `cfg-sms-timeout` | O tempo do envio e da verificação; depois, "Enviado sem confirmação" e "Sem resposta". Abaixo de 1000, vale o padrão |
| `TOKEN_BTN_RESET_DELAY_MS` | `number` | `4000` | `cfg-btn-delay` | O tempo até o botão voltar ao normal; abaixo de 500, vale o padrão |

### Ticket (só no Motor, na aba Atalhos)

| Token | Tipo | Padrão | Campo do Visual Builder | Uso |
|---|---|---|---|---|
| `TOKEN_TICKET_BASE_URL` | `string` | `'https://tickets.exemplo.invalid/ticket/'` | `cfg-ticket-url` | O endereço do ticket; o número entra codificado (`INC12#nota` vira `INC12%23nota`) |
| `TOKEN_TICKET_SUFFIX` | `string` | `'/view'` | `cfg-ticket-suffix` | O texto depois do número, como `/view` |

### Atalhos

Os 5 tokens repetem-se para cada atalho, de `N` = 1 a 70, e são editados ao clicar no atalho, no modo administrador.

| Token | Tipo | Uso |
|---|---|---|
| `TOKEN_APP_N_NAME` | `string` | O nome embaixo do ícone; `'Vazio'` nos lugares livres |
| `TOKEN_APP_N_LINK` | `string` | O endereço, o caminho de rede ou o texto a copiar; um caminho `\\servidor` leva as barras escapadas |
| `TOKEN_APP_N_TYPE` | `string` | O que o clique faz: `'link'`, `'copiar'`, `'modal_texto'`, `'copiar_campos'`, `'inserir_notas'` ou `'vazio'` (o lugar vazio); `'nova_sessao'` e o `'vazio'` com nome são de cópias antigas |
| `TOKEN_APP_N_ICON` | `string` | O ícone: a constante de um dos 16 do `APP_ICONS` (como `ICON_FOLDER`), a do tipo (`ICON_LINK`, `ICON_COPY`, `ICON_MODAL`, `ICON_FIELDS`, `ICON_NOTE`) ou a do lugar vazio (`ICON_EMPTY`) |
| `TOKEN_APP_N_MODAL_TEXT` | `string` | O texto formatado do tipo `'modal_texto'`, em Base64 |
| `TOKEN_APP_N_ACTION` | `string` | O clique nos tipos `'modal_texto'`, `'copiar_campos'` e `'inserir_notas'`: `'abrir'` abre a janela, `'direto'` copia, pede os campos ou insere |

| Tipo | O que o clique faz |
|---|---|
| `link` | Abre o endereço em uma nova aba |
| `copiar` | Copia o texto e mostra "Copiado!" |
| `nova_sessao` | Abre a própria ferramenta em uma nova aba; o endereço não conta. Só nas cópias antigas: a edição não oferece mais o tipo (D-0037) |
| `modal_texto` | Abre o texto formatado |
| `vazio` | Fica fora da grade; no modo administrador, aparece com o ícone apagado |
