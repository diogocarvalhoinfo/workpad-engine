# Regras para agentes

Regras para quem edita este projeto, pessoa ou IA, com a decisão de cada uma.

Toda mudança no `workpad-engine.html` preserva os marcadores do Quine e passa no `bash ../referencia/projetos/workpad-engine/validate.sh .`, com 0 FAIL, antes do commit.

## 1. Donos dos fatos

| Fato | Dono |
|---|---|
| A versão do produto | o topo do [`CHANGELOG.md`](CHANGELOG.md) |
| O uso, o comportamento visível e as limitações | o [`README.md`](README.md) |
| A árvore de arquivos e a arquitetura | o README, seções "Estrutura de arquivos" e "Arquitetura" |
| Os valores visuais e os `TOKEN_*` | o `workpad-engine.html`; o [`design-tokens.md`](design-tokens.md) é uma cópia verificada |
| As verificações antes do commit | o `projetos/workpad-engine/validate.sh` do repositório de referência; cada verificação está descrita no comentário dela (D-0019) |
| Os testes dos fluxos críticos | o `projetos/workpad-engine/fluxos.py` do repositório de referência (D-0013) |
| O ícone de cada conceito | o `icones.md` do repositório de referência |
| O armazenamento do navegador, as regras, as decisões e os pendentes | este arquivo |

**Quem lê o README:** quem usa a ferramenta e quem a administra. Por isso, o README segue a regra do texto para quem usa: a palavra em português vem primeiro. (D-0015)

## 2. O que muda junto

**Cópias verificadas.** Estes fatos aparecem em dois lugares, e uma verificação do `validate.sh` compara as duas cópias. Os números são os dos comentários do `validate.sh`.

| Cópia | Dono | Verificação |
|---|---|---|
| As tabelas do `design-tokens.md` (tokens CSS e padrões dos `TOKEN_*`) | `workpad-engine.html` | 6 e 18 |
| A contagem de tokens no README | `workpad-engine.html` | 6 |
| A imagem anotada e os diagramas do README | os dados nos comentários do README | 19 |
| O fecho do README, o aviso de autoria do HTML e a linha de copyright do `LICENSE` | um ao outro | 20 |
| O selo, o marcador e a regex de strip do Visual Builder | `CHANGELOG.md` | 7 |
| A linha "Versão" do README | `CHANGELOG.md` | 7 |
| O `.gitattributes` | o modelo do repositório de referência | 13 |

**Mudam no mesmo commit:**
- **Um `TOKEN_*` novo:** a declaração, o campo `cfg-*` do Visual Builder, a leitura em `syncTokensToModal()`, a substituição em `exportFile()`, a linha da tabela do `design-tokens.md` e, se quem administra o vê, a aba no README.
- **Um par de marcadores novo:** a regex de strip em `exportFile()`, com o nome partido, e o número de linhas da verificação 1 do `validate.sh`.
- **Uma função chamada por um `onclick` do HTML:** a atribuição `window.nome = nome`, que a verificação 5 confere.
- **Uma parte nova do código:** a árvore e os diagramas da arquitetura do README, gerados pelo `diagramas.py`.
- **Uma tela que muda:** a imagem anotada que a mostra, gerada de novo pelo `gerar.py`, com o preparo `projetos/workpad-engine/preparos/overview.py` do repositório de referência.
- **A versão:** os lugares da seção 5, "Fechar uma versão".

## 3. Regras

### Arquivo único e sem internet

- Escreva todo o JavaScript, o CSS e os ícones dentro do `workpad-engine.html`, sem CDN, fonte externa nem script de fora. A ferramenta serve redes sem internet, e uma dependência de fora a deixa parada sem aviso. (D-0008)
- Faça pedidos de rede só pelo `fetch(location.href)` do Quine e pelas URLs do gateway SMS (`TOKEN_SMS_BASE_URL` e `TOKEN_SMS_CHECK_URL`), estas só com o card do SMS ligado. Um recurso novo de rede entra também na CSP, e não o contrário. (D-0006, D-0008, D-0021)
- Não use `eval()`, `new Function()` nem `document.write()`. (D-0008)
- Edite em trechos, sem reescrever o arquivo inteiro, em UTF-8 sem BOM. Um formatador automático corrompe os marcadores do Quine. (D-0008)
- Não guarde no repositório uma cópia exportada, nem a edite à mão: quem precisa de uma cópia a exporta do Motor. (D-0008, D-0018)

### Quine

- Preserve os 8 pares de marcadores e as 8 regex de strip do `exportFile()`; a verificação 1 do `validate.sh` conta as linhas. (D-0008)
- Ponha nos blocos `ADMIN_*` e nos modais do Visual Builder, do editor e da exportação só o que quem usa não precisa: o export Lite os remove. Ponha nos blocos `ENGINE_ONLY` e `ENGINE_JS` só a configuração das integrações, que sai da cópia "Lite"; os valores ficam nos tokens. (D-0008, D-0044)
- Escreva as regex de strip com o nome do marcador partido (`'<!-- ADMIN_' + 'EDIT_START -->'`), e nunca inteiro. Inteiro, a regex casa com o próprio código, e o export sai cortado. (D-0009)
- Declare cada token em uma linha, como `const TOKEN_X = 'valor';`, e não com `let` nem com template literal: a regex do export casa só essa forma. O `TOKEN_NOTEPAD_TEMPLATE` fica entre aspas duplas, e os booleanos e os números, sem aspas. (D-0009)
- Grave todo texto do export pelo `toJsString()` do `exportFile()`, e por nenhum outro escape. Ele escapa a barra invertida, as aspas, as quebras de linha, o `<` e o `/*`, e nenhum texto fecha o `<script>` nem imita um marcador. Os títulos não passam pelo `escapeHTML()` no export: a página os mostra pelo `textContent`. (D-0009)
- Passe o valor por uma arrow function no segundo argumento do `replace()` (`() => valor`), e nunca como texto. Um `$&` ou um `$1` no valor vira outra coisa. (D-0009)
- Trabalhe sempre em uma cópia do `PRISTINE_HTML` (`let newHTML = PRISTINE_HTML`), e nunca o mude. Uma mudança contamina todos os exports seguintes da sessão. (D-0009)
- Não renomeie os `TOKEN_*`, os ids `cfg-*` nem os valores de tipo (`'link'`, `'copiar'`, `'nova_sessao'`, `'modal_texto'`, `'vazio'`): os exports já distribuídos e o Quine dependem deles. (D-0009)
- Teste o Quine servido por HTTP, como o `python -m http.server`. Por `file://`, no Chromium e no WebKit, o `fetch(location.href)` falha, e o export sai do `outerHTML` da página. Ao registrar um teste, diga o protocolo. (D-0009)

### Segurança

- Passe todo dado do usuário por `escapeHTML()` antes de um `innerHTML`: o nome e o link de um app, o template e o conteúdo colado. Um texto colado pode trazer HTML de um cliente. (D-0008)
- Passe o conteúdo do modal de texto pelo `sanitizeHTMLToString()` antes do Base64, no editor e no export. (D-0009)
- Passe um texto formatado pelo `normalizeHTML()` ao colar, ao abrir no editor, ao aplicar e ao mostrar, e copie as linhas do `textLines()` pelo `copyRich()`. Não guarde nem copie o HTML como ele chega: os parágrafos e as quebras de linha saem com espaços diferentes onde o texto é colado. (D-0051)

### Campos do Visual Builder

- Leia cada campo `cfg-*` com o token como alternativa: `$('cfg-pw-len') ? parseInt($('cfg-pw-len').value, 10) : TOKEN_PW_MIN_LENGTH`. No export Lite os campos não existem, e a leitura direta para o script. (D-0009)
- Leia as integrações pelo objeto `integ`, e não pelos `TOKEN_*` direto. No Motor e na cópia "Administrador", valem os campos dos endereços, ao vivo; na "Lite", os tokens. (D-0009, D-0044)
- Deixe o token de um texto editável vazio no padrão: o vazio vale o texto da página. Mostre o texto pelo `textContent`, e nunca pelo `innerHTML`. (D-0024)
- Importe a configuração só com as chaves conhecidas e os tipos certos, e o texto dos atalhos pelo `sanitizeHTMLToString()`. Não use `eval()` nem `innerHTML` com o dado do arquivo. Reconheça o arquivo pelo formato ou pela forma dos dados, e não pelo id do bloco JSON. (D-0026, D-0039)
- Valide um número com o mínimo escrito (`!isNaN(n) && n >= 1000 ? n : TOKEN_SMS_TIMEOUT_MS`), e nunca com `parseInt(x) || padrão`. O zero cairia no padrão, e um número negativo passaria. (D-0009)

### Código

- Mantenha o script principal na IIFE do `core-script`, sem `'use strict'`. Uma função chamada por um `onclick` do HTML, também no HTML gerado pelo `renderApps()`, fica no `window` por atribuição direta: `window.copyLink = copyLink`. (D-0009)
- Escreva no console só pelo `SysLogger`, que escreve sempre: não há modo de produção. Use o `error` só para falhas reais. (D-0009)
- Envie ao gateway com `fetch(url, { mode: 'no-cors' })` e um `AbortController` no tempo do `integ.timeoutMs()`, e nunca com `new Image().src`. O gateway responde com texto, e a imagem dava erro com o SMS enviado. (D-0009)
- Declare uma regex com `/g` no lugar do uso, ou zere o `lastIndex` antes. O `lastIndex` que fica de uma chamada faz a seguinte falhar. (D-0009)
- Chame o `paintBodyOverlay()` onde precisar da cor no bloco de notas, e não copie a lógica dele. (D-0009)
- Abra e feche um overlay pela classe `.open`, com `opacity` e `visibility`, e não por `display: none`. As telas de dentro de um mesmo modal, como o editor, podem usar o `display`. (D-0009)
- Com um overlay aberto, a página de fundo não rola: o `html:has(... .open)` trava o `html` e o `body`. Um overlay novo entra nessa regra. (F-0073)
- Mantenha o Motor entre 200 000 e 600 000 bytes, medidos em bytes exatos, e nunca por uma estimativa. A verificação 10 do `validate.sh` confere o limite; não suba o teto sem uma decisão nova e o CONFIRMO. (D-0020)

### CSS e tema

- Escreva os tamanhos de fonte, os espaços e os cortes do layout em `rem`, pelos tokens `--text-*` e `calc(var(--spacing) * n)`. Bordas, alturas, larguras e ícones podem ficar em `px`. (D-0004)
- Mantenha a moldura do capture-engine: o topo, as margens da área de conteúdo, o espaço entre os cards e o rodapé. Em telas largas, a interface cresce com `zoom: var(--app-zoom)` no `html`; uma medida em `vw` ou `vh` divide-se por `var(--app-zoom)`. (D-0003)
- Use um token em cada cor, raio, sombra, camada e duração, e não um valor escrito. Os nomes seguem o `regras/visual.md` do repositório de referência: cores do shadcn, raios do Tailwind, camadas `--z-*` do Bootstrap e durações do Carbon. O stylelint do modelo confere, na verificação 15. (D-0017)
- Use a configuração do stylelint do modelo da referência, `modelos/stylelint/.stylelintrc.json`, sem cópia no projeto. Uma exceção vai em um comentário `stylelint-disable-next-line`, com o motivo. (D-0017, D-0019)
- Ligue o tema escuro pela classe `dark` no `<html>`, e não por `@media (prefers-color-scheme)` no CSS. O bloco `html.dark` só redefine tokens. (D-0017)
- Ponha a largura dos cards e as colunas da grade dos atalhos no CSS, e não no JavaScript. (D-0022)
- Use só as animações do `design-tokens.md` (`shake`, `spin`, `pulse` e `fade-in-tab`), e anime o `transform` ou a `opacity`, e não as medidas do layout. (D-0017)

### Kit do aplicativo e CSP

- Mantenha no `<head>` o kit do aplicativo do capture-engine: o favicon SVG (o logo na caixa `64 64 384 384`), o `apple-touch-icon`, o manifest com os ícones, o `theme-color` e a CSP em uma `<meta>`. (D-0006)
- No Motor e na cópia "Administrador", o `connect-src` aceita `http:` e `https:`; o export "Lite" grava só as origens das URLs do SMS. Não aperte a regra das duas, que perderiam o gateway configurado ao vivo. (D-0006, D-0044)

### Catálogo do repositório de referência

A opção de cada conceito da pasta `padroes/` do repositório de referência, as mesmas do capture-engine (D-0001):

- Foco: opção B (padroes/foco.md). Um contorno de 2 px, afastado 2 px, sem outra linha.
- Botões: opção A (padroes/botoes-parados.md). Ao passar o mouse ou ao focar, só a cor muda.
- Cor escolhida: opção A (padroes/cor-escolhida.md). As cores do editor ficam paradas, e a escolhida ganha um anel.
- Cor de sucesso: opção B (padroes/cor-de-sucesso.md). O green 600 com o texto branco; o texto de "Enviado com sucesso!" fica abaixo dos 4,5:1, como exceção. (D-0002)
- Ícones: opção A (padroes/icones.md). O ícone do Lucide que o `icones.md` dá a cada conceito. A exceção é o ✓ em "Aplicar Alterações". (D-0007)

### Interação

- Ligue o modo administrador só com o mouse: 6 cliques no logo ou no nome em 3 segundos ligam, e 3 cliques em 1 segundo desligam. Não acrescente um atalho de teclado. (D-0010)
- Ao abrir o Visual Builder ou a exportação, deixe o foco no botão de trás, e não o leve para dentro do modal. Ao fechar, o foco volta ao início da página. (D-0011)
- Deixe o clique direito sem efeito fora dos campos de texto e dos atalhos, e não abra o menu do navegador. O Shift + clique direito abre o do navegador. (D-0031)
- Abra no clique direito de um atalho o menu do app, com "Visualizar" também fora do modo admin e na "Lite". O menu e o "Visualizar" ficam no núcleo, e os itens de edição, no bloco `ADMIN_JS`, que os entrega pelo `ctxAdmin`. Não ponha um item de edição fora do modo admin. (D-0045, D-0050)
- No modo admin, deixe o clique em um atalho fazer o mesmo que fora dele, e abra o painel só pelo clique direito, "Editar conteúdo". O clique no lugar vazio adiciona um atalho. (D-0045)
- Guarde o ícone escolhido de um atalho no `iconKey`, uma chave do `APP_ICONS`, e grave no `TOKEN_APP_n_ICON` a constante dela, ou a do tipo quando não há escolha. Não grave um SVG vindo da configuração: a importação aceita só uma chave da lista. (D-0046)
- Mude a ordem dos atalhos só no modo admin, pelo arrasto, e guarde a ordem nova no `TOKEN_APPS_LIST`, que o export grava lugar a lugar. Cada atalho leva o próprio ícone, e o código fica no bloco `ADMIN_JS`. Os lugares vazios ficam sempre depois dos atalhos, e a grade mostra um só. Um atalho "Oculto" de uma cópia antiga fica no lugar dele e aparece só no modo admin, e a edição não cria um atalho oculto. (D-0033, D-0034, F-0072, D-0047)
- Dê a cada botão só com ícone um `title`, que o tooltip do app mostra, e não deixe o tooltip nativo do navegador aparecer. O código do tooltip fica fora do bloco `ADMIN_JS`, para valer na "Lite". Um atalho leva o nome no `data-tip`, e o tooltip aparece só com o nome cortado. (D-0035, D-0036)

### Idioma

- **Documentação** (README, `AGENTS.md`, `CHANGELOG.md`, `design-tokens.md`, commits): português neutro, com a tabela de palavras do repositório de referência. Um termo da interface aparece como está, entre aspas retas ("Lite").
- **Interface:** português neutro, para equipes de suporte de qualquer país de língua portuguesa, com o texto curto como um rótulo. As palavras de propósito ficam: "Password", "ticket", "SMS", "gateway", "URL", "Visual Builder", "Lite" e "Modo Teste". (D-0027)
- **Código:** inglês nos comentários novos. Os ids, os tokens e os valores de tipo antigos ficam em português (F-0025, em "Pendentes").

### Versões e changelog

- Escreva o `CHANGELOG.md` no [Keep a Changelog 1.1.0](https://keepachangelog.com/pt-BR/1.1.0/), com as categorias Adicionado, Modificado, Obsoleto, Removido, Corrigido e Segurança, nessa ordem e só as que têm entradas. (D-0014)
- Numere as versões em SemVer. Major é quando quem distribui precisa refazer algo: um `TOKEN_*`, um id `cfg-*`, um valor de tipo ou o formato do export. Minor é uma funcionalidade nova, e patch, uma correção. (D-0014)

### Validação

- Execute `bash ../referencia/projetos/workpad-engine/validate.sh .` na pasta do projeto antes de cada commit; precisa dar 0 FAIL. Ele leva cerca de 5 minutos, quase todos nos fluxos. No Windows, use o Git Bash ou o WSL. (D-0013)
- O `validate.sh` completo precisa destes programas (D-0013):
  - o Bash: no Windows, o Git Bash ou o WSL;
  - o Python 3 com o `playwright`, os navegadores do `python -m playwright install` e o Edge e o Chrome instalados;
  - o Node.js com o `npx`, para a sintaxe e o stylelint;
  - o clone do repositório de referência na pasta `referencia`, ao lado do projeto, onde fica o `validate.sh`.
- Um `[SKIP]` não é um PASS: a verificação não executou. Um `[ABERTO]` é o teste de um achado ainda não corrigido, que o commit da correção tira da lista `OPEN` do `fluxos.py`. (D-0013)
- Teste no navegador o que a mudança toca, com o Playwright ou à mão. (D-0013)
- Chame o repositório que guarda os modelos, os geradores e os testes de fluxo de "repositório de referência", nos arquivos e nos commits, e nunca pelo nome dele no GitHub. (referência D-0051)
- Confira a cópia "Lite" pelo `validate.sh`, que a monta a partir do Motor com as regex de strip do `exportFile()` (verificação 12). O `fluxos.py` a exporta e a abre nos 4 navegadores. (D-0018)

## 4. Armazenamento do navegador

A ferramenta grava uma chave só, no `localStorage`. O histórico do SMS, o bloco de notas e o modo administrador ficam na memória da página e se perdem ao fechar.

| Chave | Valor | Quem grava |
|---|---|---|
| `theme` | `dark` ou `light` | o botão do tema, na página e na página da configuração. Sem a chave, vale o tema do sistema. |

## 5. Fechar uma versão

1. Troque `## [Unreleased]` por `## [X.Y.Z] - AAAA-MM-DD`.
2. Atualize a versão nas cópias que o `validate.sh` confere: a linha "Versão" do README e três lugares do HTML. São o selo `>X.Y.Z</span>` do Visual Builder, o comentário `<!-- VISUAL BUILDER MODAL (X.Y.Z) -->` e a regex de strip do Visual Builder no `exportFile()`. Sem a regex, o export Lite deixa de remover o Visual Builder.
3. Execute o `bash ../referencia/projetos/workpad-engine/validate.sh .`, que deve dar 0 FAIL.
4. Faça o teste no navegador da lista abaixo e escreva o resultado na entrada do changelog.
5. Faça o commit `docs(changelog): versão X.Y.Z`.
6. Crie a tag leve `vX.Y.Z` nesse commit, com CONFIRMO.
7. Faça o push e a release `vX.Y.Z` com o `workpad-engine.html` anexado, com CONFIRMO. Confira que o arquivo da release é igual ao da tag.

### Teste no navegador

Os testes que o `fluxos.py` não cobre. O agente pode fazê-los com o Playwright (D-0013).

**Motor e export Administrador:**
- 6 cliques no logo ou no nome em menos de 3 segundos ligam o modo administrador, e 3 cliques em menos de 1 segundo o desligam.
- O Visual Builder do export Administrador abre com as 4 abas (Interface, Bloco de Notas, Atalhos e Password), com os campos dos endereços do gateway e do ticket.
- O editor de texto aplica o negrito e as cores, aceita uma imagem colada e abre o modo de foco.
- O título, a cor, os apps e o template do bloco de notas ficam no arquivo exportado, e um novo export dele sai válido.
- A configuração exportada abre como página, e importada em um Motor limpo preenche os campos e os atalhos.

**Export Lite:**
- O console não mostra nenhum erro, e 6 cliques no logo ou no nome não fazem nada.
- Os apps abrem, o "Copiar" mostra "Copiado!", e o modal de texto mostra o conteúdo formatado.
- Por HTTPS, o "Copiar Conteúdo" do modal colado no Word mantém o negrito, as cores e as listas.
- As dicas da password mostram as regras gravadas, e o rodapé mostra o ano corrente.
- Para os dois itens do gateway, ligue o card do SMS no Visual Builder antes do export.
- Com o gateway sem resposta, o botão do Modo Teste aparece; o envio simulado mostra o sucesso, e ao desligar o estado volta.
- Com uma URL do gateway que não responde, o botão diz "Enviado sem confirmação" depois do `TOKEN_SMS_TIMEOUT_MS`.

## 6. Decisões

Estas decisões foram confirmadas pelo dono do projeto e não se revertem sem a aprovação dele.

- **D-0001:** as opções do catálogo do repositório de referência são as do capture-engine: foco B, botões A, cor escolhida A, cor de sucesso B e ícones A. O capture-engine é a referência de acabamento. Origem: o dono, em 24 de novembro de 2026.
- **D-0002:** o "Enviado com sucesso!" fica no green 600 (`#16a34a`), com o texto branco a 3,30:1, como no capture-engine (D-0191 de lá). O texto curto fica abaixo dos 4,5:1 da WCAG 2.2 AA por escolha. Custo: esse texto não cumpre a WCAG 2.2 AA. Origem: o dono, em 24 de novembro de 2026, no plano da 5.1.0.
- **D-0003:** a moldura e o zoom são os do capture-engine 29.14.0. São a rampa `--app-zoom` nas telas largas, o modo compacto só quando falta altura, a coluna única até `56.25rem` e o telefone. Sai o zoom das media queries de altura, que anulava o Ctrl + do navegador (F-0003) e encolhia o texto onde a página cabia (F-0006). Medido no Edge do dono, em 29 combinações de escala do Windows e de zoom: a moldura a 0 px da do capture-engine. Origem: o dono, em 25 e 26 de novembro de 2026.
- **D-0004:** os tamanhos de fonte, os espaços e os cortes do layout ficam em `rem`, como no capture-engine (D-0082 de lá). O texto acompanha o tamanho de letra escolhido no navegador, e com a letra padrão (16 px) nenhum pixel muda. Revoga a regra antiga "px em vez de rem" da seção 3.4. Origem: a auditoria de 24 de novembro de 2026 (F-0003) e o plano da 5.1.0.
- **D-0005:** a barra do topo é a do capture-engine: o logo e o nome à esquerda, e as ações à direita. O Admin Gate fica no logo e no nome, que não se selecionam. A segunda palavra do nome fica mais leve e a 50%, como lá. O nome é um logotipo, que a WCAG 2.2 (critério 1.4.3) isenta do contraste mínimo, e o teste de contraste não o mede. Cada card leva o próprio cabeçalho. Origem: o dono, no exemplo 10, aprovado no Edge em 26 de novembro de 2026.
- **D-0006:** o kit do aplicativo é o do capture-engine: o favicon SVG, o `apple-touch-icon` de 180 px, os ícones do manifest (192, 512 e 512 maskable) e o `theme-color` `#000000`. Os ícones têm fundo preto e o desenho na mesma fração da caixa. A CSP fica em uma `<meta>`. No Motor, o `connect-src` aceita `http:` e `https:`, porque só o Motor configura o gateway, e o export grava só as origens das URLs do SMS. Medido: no Lite, a CSP recusa um `fetch` para outra origem, e o envio ao gateway configurado passa nos quatro navegadores. Origem: o plano da 5.1.0 (F-0015).
  - Substituída em parte pela D-0044: a cópia "Administrador" tem a CSP do Motor, e só a "Lite" grava as origens do SMS.
- **D-0007:** o botão "Aplicar Alterações" da edição de um app usa o ✓ (`check`), e não o disquete de Guardar, como no capture-engine (D-0190 de lá). Os outros ícones seguem o `icones.md`: na exportação, o Administrador usa o `shield-check` e o Lite, o `user`, como lá. Origem: o plano da 5.1.0 (F-0014), na dúvida a forma do capture-engine.
- **D-0008:** as regras do arquivo único, do Quine e da sanitização vêm dos quatro contratos do motor. O arquivo é a aplicação inteira e funciona sem internet, e copia a si mesmo com a configuração. Um dado do usuário só chega ao DOM sanitizado, e o Lite funciona sem os blocos do administrador. Custo: nenhum recurso de fora, e cada edição conferida pelo `validate.sh`. Origem: a seção 0 do `agents.md` antigo, registrada como decisão no plano da 5.1.0 (F-0019).
- **D-0009:** as regras de código antigas ficam. São o token como alternativa aos campos do Visual Builder, as regex de strip partidas, o `replace()` com arrow function e o `fetch` no-cors do gateway. Cada uma corrigiu um defeito das versões V3.7 a V5.0, descrito no changelog. Do plano da 5.1.0, entram o `toJsString()` como escape único do export (F-0001, F-0031) e o `SysLogger` sem modo de produção (F-0018). Custo: nenhum. Origem: as seções 1 e 3 do `agents.md` antigo, no plano da 5.1.0 (F-0019).
- **D-0010:** o modo administrador liga só com o mouse, com os 6 cliques no logo ou no nome, igual ao capture-engine, sem atalho de teclado. Causa: o capture-engine liga o modo administrador assim, e o dono quis os dois iguais. Custo: quem usa só o teclado não liga o modo administrador; tudo o mais é alcançável pelo Tab. Origem: o dono, em 27 de novembro de 2026.
- **D-0011:** o foco dos modais é o do capture-engine. Ao abrir o Visual Builder ou a exportação, o foco fica no botão de trás, e ao fechar volta ao início da página. Tudo dentro do modal é alcançável pelo Tab. Custo: o foco não entra sozinho no modal, e quem usa o teclado avança com o Tab. Origem: o dono, em 27 de novembro de 2026, depois do teste do passo 3.5 no Chrome.
- **D-0012:** a licença fica a MIT, e o repositório vai abrir. O `LICENSE` tem o texto oficial, e o aviso do topo do HTML e o fecho do README usam a forma do repositório público. Custo: enquanto o repositório for privado, a licença diz mais do que ele mostra. Origem: o dono, em 24 de novembro de 2026 (F-0020, aceito por escolha).
- **D-0013:** o agente testa no navegador o que muda, e os testes dos fluxos críticos ficam no repositório de referência, em `projetos/workpad-engine/fluxos.py`, como os do capture-engine. O `validate.sh` os executa pelo clone `../referencia`, no Edge, no Chrome, no Firefox e no WebKit. Revoga a regra antiga "NÃO abrir o browser para testar". Os quatro achados `Alto` da auditoria só apareceram no navegador. Custo: uma mudança nos testes é um commit da referência, e o `validate.sh` leva cerca de 5 minutos. Origem: o dono, em 24 de novembro de 2026 (F-0012).
- **D-0014:** as versões seguem o SemVer desde a 5.1.0, e o changelog, o Keep a Changelog 1.1.0, com as categorias em português. As tags antigas `v0.1` a `v5.0` ficam; as novas são leves e chamam-se `vX.Y.Z`. Custo: nenhum. Origem: o plano da 5.1.0 (F-0016, F-0026).
- **D-0015:** o README fala com quem usa e com quem administra, e não com quem edita o código. Este arquivo guarda as regras, as decisões e o que o código não mostra. Ele não tem listas de funções e de variáveis, a descrição do código nem números de linha. As listas envelheciam a cada edição, e nada avisava. Custo: quem edita lê o código para saber onde fica cada função. Origem: o plano da 5.1.0 (F-0016, F-0029).
- **D-0016:** os padrões de fábrica da 5.1.0 são escolhas do dono. A cor principal é `#666666`, igual nos dois temas, com o texto de maior contraste. O bloco de notas vem só com o modelo, e o SMS abre no modo livre, com o cadeado para o modelo. Os cartões de exportação descrevem o conteúdo. O placeholder é "Password", sem o lembrete do Active Directory, porque a password muitas vezes fica permanente. Custo: um export antigo continua com os valores dele. Origem: o dono, em 26 de novembro de 2026 (F-0005, F-0023, F-0027).
- **D-0017:** os tokens visuais seguem o `regras/visual.md` do repositório de referência. As cores têm os nomes do shadcn, os raios usam os degraus do Tailwind, e as camadas, a escala do Bootstrap. As durações são as do Carbon, e o tema vem da classe `dark` no `<html>`. O CSS passa no stylelint do modelo, sem mudar a configuração. Custo: cada nome trocado foi provado com zero pixels diferentes. Origem: o plano da 5.1.0 (F-0013).
- **D-0018:** o repositório não guarda uma cópia exportada, como o capture-engine. A cópia "Lite" de exemplo sai; quem precisa de uma cópia liga o modo administrador no Motor e exporta a "Lite". O `validate.sh` monta a "Lite" a partir do Motor, e o `fluxos.py` a exporta nos 4 navegadores. Custo: o repositório não mostra uma cópia pronta. Origem: o dono, em 28 de novembro de 2026.
- **D-0019:** o `validate.sh` e o `.stylelintrc.json` saem da raiz, como no capture-engine (D-0196 de lá). O script mora no repositório de referência, em `projetos/workpad-engine/validate.sh`, com os testes dos fluxos, e o stylelint usa o modelo de lá, sem cópia. Execute-o na pasta do projeto: `bash ../referencia/projetos/workpad-engine/validate.sh .`. Os dois projetos ficam com a mesma raiz e a mesma forma de validar. Custo: sem o clone da referência, o projeto não se valida. Origem: o dono, em 28 de novembro de 2026.
- **D-0020:** o Motor fica entre 200 000 e 600 000 bytes, e a verificação 10 do `validate.sh` confere. O teto é o do capture-engine (D-0157 de lá), e o piso pega um arquivo cortado. Substitui a comparação com a linha "Tamanho" do README, que mudava a cada commit. Custo: subir o teto pede uma decisão nova e o CONFIRMO. Medido: a 5.2.0 fica perto de 330 000 bytes. Origem: a auditoria de 28 de novembro de 2026 (F-0037).
- **D-0021:** o card do SMS vem desligado no Motor, e a página só chama o gateway e só mostra o Modo Teste com ele ligado. A ferramenta serve primeiro ao bloco de notas e aos atalhos; sem o card, nada vai para a rede. Substitui, na D-0016, os padrões do SMS como uso principal. Custo: quem usa o SMS liga o card no Visual Builder. Medido: com o card desligado, 0 pedidos ao gateway nos 4 navegadores. Origem: o dono, em 28 e 29 de novembro de 2026 (F-0038, F-0039).
- **D-0022:** a área dos cards tem 3 colunas: o card dos atalhos ocupa as colunas dos cards escondidos, e sem ele os outros dividem a largura. A grade dos atalhos enche a largura do card, e são 70 lugares. A "Situação do Ticket" é opcional. Custo: cada lugar custa cerca de 650 bytes. Medido no Edge: com 70 atalhos, só os atalhos, a página rola 25 px em 1536 × 777 e 40 px em 1280 × 633. Origem: o dono, em 28 e 29 de novembro de 2026 (opção de 70 lugares).
- **D-0023:** no modo administrador, a grade mostra os atalhos até o último preenchido e um lugar vazio; fora dele, só os preenchidos. Escolhida a opção B entre 2; a outra mostrava os 70 lugares. Custo: para pôr um atalho longe dos outros, preencha os lugares antes dele. Origem: o dono, em 28 de novembro de 2026.
- **D-0024:** os títulos dos cards e os textos do aviso "Antes de começar" são editáveis no Visual Builder, como o `TOKEN_USER_LABEL` do capture-engine. Os 7 tokens ficam vazios no padrão, e o vazio vale o texto da página. Custo: 7 tokens a mais no export. Medido: o exemplo do dono cabe em 1280 × 633 e em 360 × 800, e um texto com aspas, barra invertida, `</script>` e `$&` volta igual nos dois exports. Origem: o dono, em 28 de novembro de 2026.
- **D-0025:** no bloco de notas, o Ctrl+A seleciona só o campo, para proteger os rótulos. Um texto colado que começa pelo primeiro rótulo e traz todos os rótulos do modelo, na ordem, substitui o bloco inteiro. Custo: o que estava escrito é trocado, e o Ctrl+Z não o traz de volta. Medido nos 4 navegadores. Origem: o dono, em 29 de novembro de 2026 (F-0041, solução 1).
- **D-0026:** o "Gerar Workflow" vira "Configuração". A página `.html` continua uma ficha para ler e copiar, no padrão visual e com o tema automático. Ela leva os dados em um JSON que o navegador não executa. "Importar configuração" lê esse JSON e preenche o Visual Builder e os atalhos. Custo: a página da 5.1.0 não se importa. Medido: a ida e volta sai igual nos 4 navegadores, e um arquivo mexido não executa nada. Origem: o dono, em 29 de novembro de 2026 (F-0042, F-0043, F-0044).
- **D-0027:** o texto da interface é em português neutro, para equipes de suporte de qualquer país de língua portuguesa, como o capture-engine (D-0187 de lá). As palavras de propósito são "Password", "ticket", "SMS", "gateway", "URL", "Visual Builder", "Lite" e "Modo Teste". Substitui a parte de "Idioma" da D-0016. Custo: nenhum. Origem: a auditoria de 28 de novembro de 2026 (F-0050).
- **D-0028:** o aviso "Antes de começar" vem desligado no Motor (`TOKEN_REQUIRE_CONSENT = false`), e o bloco de notas abre direto. Ligado, o aviso pedia dois cliques a cada abertura (a confirmação e o "Continuar"), e a equipe que o quer liga o interruptor no Visual Builder. Custo: uma equipe que contava com o aviso precisa ligá-lo antes do export. Uma cópia já exportada mantém o valor gravado. Origem: o dono, em 29 de novembro de 2026.
- **D-0029:** a "Situação do Ticket" vem desligada no Motor (`TOKEN_SHOW_TICKET_STATUS = false`), e o card dos atalhos mostra só os atalhos. O endereço padrão dos tickets é um exemplo (`tickets.exemplo.invalid`), e o campo só funciona depois que a equipe configura o endereço na aba Integrações. A equipe que o quer liga o interruptor "Situação do ticket" na aba Interface. Custo: uma equipe que usava o campo precisa ligá-lo antes do export. Uma cópia já exportada mantém o valor gravado. Origem: o dono, em 29 de novembro de 2026.
  - Substituída em parte pela D-0030, na aba do interruptor: ele fica na aba Atalhos.
- **D-0030:** o Visual Builder tem uma aba por card, como o capture-engine: Interface, Bloco de Notas, Atalhos e Password. O card do SMS estava em 3 abas, e a "Situação do Ticket" em 2. Os endereços do gateway e do ticket ficam nessas abas, entre os marcadores `ENGINE_ONLY`, e a aba Integrações sai. Uma linha com `data-depends` fica escondida com o interruptor desligado. Os ids `cfg-*`, a configuração e os tempos em milissegundos não mudam. Custo: o export Administrador corta linhas, e não uma aba. Origem: o dono, em 29 de novembro de 2026, com o protótipo aprovado.
  - Substituída em parte pela D-0044: só a "Lite" corta as linhas `ENGINE_ONLY`.
- **D-0031:** o clique direito segue o capture-engine (D-0217 de lá). Fora dos campos de texto, ele não faz nada, e o Shift + clique direito abre o menu do navegador. No modo admin, um atalho abre o menu do app, com "Editar", no estilo do menu do capture-engine. A configuração continua nos botões da barra do topo, e a cópia "Lite" fica sem o menu. Custo: o menu do navegador some fora dos campos. Medido no Edge, no Firefox e no WebKit, também na "Lite". Origem: o dono, em 30 de novembro de 2026.
  - Substituída em parte pela D-0045 e pela D-0050: o menu tem mais itens, e a "Lite" tem o "Visualizar".
- **D-0032:** na página da configuração, "Ligado" e "Desligado" têm o texto na cor normal e um ponto antes, verde (`--color-success`) ou vermelho (`--color-red-500`). É o jeito da barra de estado do capture-engine e do estado do gateway. O título e as seções saem sem a linha de baixo. Escolhida a opção A entre 2; a outra coloria o texto, e nenhum verde passava nos 4,5:1 nos dois temas. Custo: nenhum. Origem: o dono, em 30 de novembro de 2026.
- **D-0033:** no modo admin, os atalhos mudam de lugar pelo arrasto, como as miniaturas do capture-engine. Ao soltar, a ordem do `TOKEN_APPS_LIST` muda, e o export grava cada atalho no lugar novo. Não há outro jeito de mudar a ordem: é uma exceção à WCAG 2.2, critério 2.5.7, por escolha do dono. Custo: quem usa só o teclado não muda a ordem. Medido nos 4 navegadores, também nas duas cópias exportadas. Origem: o dono, em 30 de novembro de 2026.
- **D-0034:** o menu de um atalho, no modo admin, tem "Editar" e "Duplicar". A cópia entra logo depois do original e ocupa um lugar vazio; com os 70 lugares cheios, "Duplicar" fica desativado. Os lugares vazios ficam sempre no fim. Custo: um atalho escondido ("Oculto") também vai para o fim da lista. Origem: o dono, em 30 de novembro de 2026.
  - Corrigida pelo F-0072, no custo: o atalho "Oculto" fica no lugar dele, e no modo admin aparece com o nome, para voltar ao tipo.
  - Substituída em parte pela D-0045: o "Editar" do menu passa a "Editar conteúdo", ao lado de "Visualizar", "Renomear" e "Tipo".
- **D-0035:** os botões só com ícone mostram o tooltip do app, como o capture-engine. Ele é escuro no tema claro e claro no escuro, e aparece depois de meio segundo no mouse e na hora pelo teclado. O `title` vira o tooltip e o nome para o leitor de tela. O tooltip nativo do navegador demorava e não aparecia pelo teclado. Custo: nenhum. Medido nos 4 navegadores, também na "Lite". Origem: o dono, em 30 de novembro de 2026.
- **D-0036:** um atalho com o nome cortado mostra o nome inteiro no tooltip do app; um nome que cabe não mostra tooltip. O card corta os nomes com mais de 96 px, como "Biblioteca de s…". Custo: nenhum. Origem: o dono, em 30 de novembro de 2026.
- **D-0037:** o tipo "Nova sessão" sai da edição de um atalho, e o atalho "Nova Sessão" sai da lista padrão; os seguintes sobem um lugar. Quem quer abrir um programa configura o link dele. Um atalho antigo desse tipo continua funcionando, e a edição mostra o tipo só para ele, para não o guardar como "Oculto". O valor `'nova_sessao'` fica no código (D-0009). Custo: nenhum. Origem: o dono, em 30 de novembro de 2026.
- **D-0038:** o produto se chama Workpad Engine, e o arquivo, `workpad-engine.html`. O nome fica no título, no manifest, no aviso de autoria e nos padrões do título e do rodapé; o console usa o `[WE]`. O histórico começa limpo, e o changelog, na 1.0.0. Os `TOKEN_*`, os ids `cfg-*` e os valores de tipo não mudam (D-0009). O ticket de exemplo passa a `tickets.exemplo.invalid`. Custo: uma cópia exportada antes guarda o nome dela. Origem: o dono, em 30 de novembro e 1 de dezembro de 2026.
- **D-0039:** a configuração exportada leva o formato `workpad-engine-config`, no bloco JSON `config-data`. A importação lê o primeiro bloco JSON da página. Ela aceita o formato novo, ou outro formato com campos `cfg-*` que o Motor conhece e uma lista de atalhos. Assim, um arquivo de uma cópia anterior à 1.0.0 também entra. Custo: um JSON qualquer com essa forma é aceito, e só os campos válidos mudam (`applyConfig()`). Medido: o arquivo anterior importa nos 4 navegadores, e um JSON de outro app é recusado. Origem: o dono, em 1 de dezembro de 2026.
- **D-0040:** os ids e as classes do código não levam o nome do produto, como no capture-engine. A barra do topo é o `#top-bar`, com o `#brand`, o `#brand-logo`, o `#brand-name` e o `#top-actions`, e o tooltip é o `.app-tip`. Uma próxima troca de nome não muda nenhum id. Custo: nenhum. Medido em 1536 × 777 e 390 × 844, nos dois temas, em RGB: 0 pixels diferentes no Firefox e no WebKit. No Edge, as diferenças ficam no ruído de duas capturas do mesmo arquivo. Origem: o dono, em 1 de dezembro de 2026.
- **D-0041:** os textos de fábrica servem a qualquer equipe. Os atalhos são Painel e Wiki (links), Documentos, Modelos, Relatórios e Arquivo (caminhos em `\\servidor`) e Reparar sistema (um texto com os comandos do DISM e do `sfc`). O card do SMS se chama "Envio por SMS", e o modelo das notas usa "Problema". Um atalho de texto guarda o que se cola sempre, e não uma mensagem a uma pessoa. Custo: uma cópia já exportada mantém os textos dela. Origem: o dono, em 2 de dezembro de 2026, depois de uma pesquisa sobre conteúdo de exemplo.
  - Substituída em parte pela D-0046: o atalho "Arquivo" passa a "Arquivo morto", e cada atalho de fábrica tem o próprio ícone.
- **D-0042:** o menu de um atalho, no modo admin, ganha "Eliminar", com o ✕ e sem janela de confirmação, como o "Eliminar sessão" do capture-engine (D-0118 e D-0225 de lá). O lugar fica vazio, sem o nome, o link e o texto, e vai para o fim. "Excluir" quer dizer "deixar de fora" em Portugal, e a lixeira é dos itens que voltam. Custo: não há como desfazer; o atalho volta só pelo Motor ou por uma configuração guardada. Origem: o dono, em 2 de dezembro de 2026.
- **D-0043:** o nome de um arquivo guardado segue o capture-engine: o título sem acentos e o tipo, em maiúsculas, a hora e a data, como `WORKPAD-ENGINE-LITE-14h32m-03-dez-2026.html`. Os tipos são `ADMIN`, `LITE` e `CONFIGURACAO`. Antes, o título mantinha as letras dele e o tipo ia em minúsculas, e os dois projetos guardavam com padrões diferentes. Custo: nenhum. Origem: o dono, em 2 de dezembro de 2026.
- **D-0044:** a cópia "Administrador" sai completa, como no capture-engine: com os campos do gateway e do ticket e a CSP do Motor. Ela substitui o Motor se ele se perder. Só a "Lite" perde os campos e fala só com as origens do SMS. Antes, a cópia "Administrador" não mudava o gateway, e o dono a usava como a original. Custo: a CSP dessa cópia aceita qualquer endereço `http:` e `https:`. Origem: o dono, em 2 de dezembro de 2026, depois do teste em uma VDI.
- **D-0045:** o menu do clique direito em um atalho tem "Visualizar", "Editar conteúdo", "Tipo", "Renomear" (F2, no lugar), "Duplicar" e "Eliminar", na ordem B entre 4. O lugar vazio tem "Adicionar atalho", e o título de um card, "Renomear". O menu copia o do capture-engine. No modo admin, o clique faz a ação real do atalho, e o clique no lugar vazio adiciona um. Renomear pedia o painel, e o clique no admin escondia o comportamento de quem usa. Custo: o painel abre só pelo menu. Origem: o dono, em 3, 15 e 19 de dezembro de 2026.
  - Substitui em parte a D-0031 e a D-0034, nos itens do menu.
- **D-0046:** "Trocar ícone" dá "Padrão do tipo" e 16 ícones do Lucide 1.47.0, para qualquer tipo, e o escolhido tem o anel da cor escolhida do capture-engine. O `TOKEN_APP_n_ICON` guarda a constante do ícone, e a configuração, a chave. O globo deixa de ser fixo no 1.º lugar. Os atalhos de fábrica ganham os ícones do protótipo, e o "Arquivo" passa a "Arquivo morto". O ícone saía só do tipo, e quatro atalhos de fábrica tinham o mesmo desenho. Custo: cerca de 6 KB. Origem: o dono, em 2 e 15 de dezembro de 2026.
  - Substitui em parte a D-0041, no nome e nos ícones dos atalhos de fábrica.
- **D-0047:** o tipo "Oculto" sai da edição de um atalho, como o "Nova sessão" saiu (D-0037): o "Eliminar" (D-0042) faz o que ele fazia. Um atalho oculto de uma cópia antiga continua escondido, aparece no modo admin e mostra o tipo só para ele. O valor `'vazio'` fica (D-0009), porque é também o do lugar vazio. Custo: nenhum. Origem: o dono, em 2 e 15 de dezembro de 2026.
- **D-0053:** o Texto e o Copiar escolhem o que o clique faz. No Texto, "Abrir a janela" (o padrão) ou "Copiar direto", que copia o texto formatado e mostra "Copiado!" no atalho; no Copiar, "Copiar" (o padrão) ou "Inserir no bloco de notas" (D-0049). A escolha fica no `TOKEN_APP_n_ACTION` (`'abrir'`, `'direto'` ou `'inserir'`) e na chave `action` da configuração; sem ela, o clique é o de antes. Escolha: um token por atalho, entre 2. Custo: 70 tokens, cerca de 3 KB. Origem: o dono, em 19 de dezembro de 2026.
- **D-0052:** o painel de um atalho tem a mesma ordem em todo tipo: nome, tipo e conteúdo. O conteúdo é "Endereço" no Link, uma caixa de várias linhas no Copiar e o editor no próprio painel no Texto, sem o passo "Concluir Edição". A troca de tipo leva o conteúdo: o texto vira texto puro, linha a linha, e o caminho vira o texto. Substitui a regra do F-0068. O dono perdeu o texto do "Reparar sistema" ao trocar o tipo. Escolha: a opção A, entre 2. Origem: o dono, em 19 de dezembro de 2026.
- **D-0048:** o Copiar pede os campos de um texto entre chaves, como `{nome}`, antes de usá-lo. Cada campo aparece uma vez, na ordem do texto, na janela do "Visualizar", que vale também na "Lite". O Esc volta sem copiar, e um caminho sem chaves é copiado na hora. O dono repetia textos com um nome ou um número trocado. Escolha: os campos automáticos no Copiar, e não um tipo próprio, para a ferramenta ficar simples. Custo: um texto com `{palavra}` de verdade pede um campo. Origem: o dono, em 2 e 20 de dezembro de 2026.
- **D-0049:** o "Ao clicar" do Copiar escolhe entre "Copiar" e "Inserir no bloco de notas". O texto entra no campo das notas usado por último, no cursor, ou no fim do "Texto do ticket", como digitado (`setRangeText()` e um evento `input`). Com as notas escondidas, o texto é copiado. O dono colava as mesmas frases nas notas. Escolha: uma opção do Copiar, e não um tipo próprio. Custo: o Ctrl+Z não desfaz a inserção. Origem: o dono, em 2 e 20 de dezembro de 2026.
- **D-0051:** as linhas de um texto formatado ficam iguais. No editor e no "Visualizar", cada linha é um parágrafo sem espaço em volta. Na cópia, cada linha é um `<div>` sem estilo, e o destino lhe dá a linha do próprio Enter. A normalização vale ao colar, ao aplicar e ao mostrar; listas, `<pre>` e tabelas ficam inteiras. O texto misturava parágrafos e quebras, com espaços diferentes no destino. Escolha: a forma B entre 3, medida no Word. Origem: o dono, em 19 e 20 de dezembro de 2026.
- **D-0050:** "Visualizar" mostra o texto, o endereço ou o caminho de um atalho, para ler e copiar, também fora do modo admin e na "Lite". É a tela do texto de hoje, com "Abrir" em um link e "Editar" só no modo admin, que abre o painel. Quem usa a "Lite" não tinha como ver um caminho antes de copiá-lo. Custo: o menu sai do bloco `ADMIN_JS` para o núcleo. Origem: o dono, em 15 de dezembro de 2026.
  - Substitui em parte a D-0031: a "Lite" tem o menu do atalho.

## 7. Pendentes

- **F-0025:** a zona do código está em português: os comentários antigos, os ids `cfg-*` (`cfg-cor-principal`, `cfg-modo-livre`) e os valores de tipo (`'copiar'`, `'vazio'`). Os ids e os valores de tipo ficam, porque os exports já distribuídos os usam; só os comentários podem passar ao inglês. Origem: a auditoria de 24 de novembro de 2026.
- **F-0054:** as provas de zero pixels da 5.1.0 não valem. O script comparava as capturas em RGBA, e nesse modo o `getbbox()` do Pillow lê só o canal alfa: duas capturas diferentes davam iguais. São as 270 capturas dos tokens (D-0017), as do `rem` (D-0004) e as 72 do F-0004 e do F-0010. A 5.2.0 refez as suas com a comparação em RGB. Origem: a execução da 5.2.0, em 29 de novembro de 2026.
- **P-0001:** há marcas "WorkPad" válidas para software (classes 9 e 42) na União Europeia, no Reino Unido, na Alemanha e nos Estados Unidos. No Brasil, as do INPI estão canceladas ou vencidas. O dono manteve o nome, e um dono dessas marcas pode pedir a troca. Origem: a busca no TMview, em 2 de dezembro de 2026, antes da 1.0.0.

## 8. IDs

Os IDs novos seguem o formato `D-0001` (decisão), `P-0001` (pendente que não veio de uma auditoria) e `F-0001` (achado de auditoria). O ID vai no fim do título do commit, entre parênteses.

Os IDs até F-0070 e D-0037 são de antes da 1.0.0, e a numeração continua. As decisões D-0001 a D-0037 citam versões, tags e entradas do changelog de antes da 1.0.0, que ficaram fora deste repositório.

Os comentários antigos do código citam outros formatos, que ficam como estão (F-0025): `A1`, `M1` a `M13` e `B1` a `B13`, achados de uma revisão antiga, e marcas de versão como `[V3.7 FAANG]`. Eles não usam a letra `F` nem a `D`, e não mudam a numeração.
