# Workpad Engine

![HTML: arquivo único](https://img.shields.io/badge/HTML-arquivo%20%C3%BAnico-E34F26?style=flat-square&logo=html5&logoColor=white) ![Dependências: zero](https://img.shields.io/badge/depend%C3%AAncias-zero-59636e?style=flat-square) ![Funciona: sem internet](https://img.shields.io/badge/funciona-sem%20internet-59636e?style=flat-square) ![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-59636e?style=flat-square)

Ferramenta para guardar atalhos de links, caminhos e textos, com um bloco de notas, em um único arquivo HTML que abre no navegador e funciona sem internet.

<!-- cartoes: logotipo=docs/images/logo.svg; arquivo=workpad-engine.html; site=diogocarvalhoinfo.github.io/workpad-engine; cor=#666666 -->
<a href="https://github.com/diogocarvalhoinfo/workpad-engine/releases/latest/download/workpad-engine.html"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/card-download-dark.svg"><img src="docs/images/card-download-light.svg" alt="Download do Workpad Engine: workpad-engine.html" width="300" height="78"></picture></a><br>
<a href="https://diogocarvalhoinfo.github.io/workpad-engine/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/card-site-dark.svg"><img src="docs/images/card-site-light.svg" alt="Abrir o site do Workpad Engine: diogocarvalhoinfo.github.io" width="300" height="78"></picture></a>

## Índice

1. [O que é](#1-o-que-é)
2. [Para quem é](#2-para-quem-é)
3. [Stack](#3-stack)
4. [Conceitos](#4-conceitos)
5. [Início rápido](#5-início-rápido)
6. [Usar no dia a dia](#6-usar-no-dia-a-dia)
7. [Configurar e distribuir](#7-configurar-e-distribuir)
8. [Privacidade](#8-privacidade)
9. [Limitações conhecidas](#9-limitações-conhecidas)
10. [Resolução de problemas](#10-resolução-de-problemas)
11. [Perguntas frequentes](#11-perguntas-frequentes)
12. [Requisitos](#12-requisitos)
13. [Estrutura de arquivos](#13-estrutura-de-arquivos)
14. [Arquitetura](#14-arquitetura)
15. [Contribuição](#15-contribuição)
16. [Licença](#16-licença)

## 1. O que é

<!-- imagem-anotada: url=http://127.0.0.1:8831/workpad-engine.html; saida=docs/images/overview.svg; preparo=workpad-engine-overview; navegador=chromium -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.svg"><img src="docs/images/overview.svg" alt="Primeira tela do Workpad Engine em uso, com o bloco de notas preenchido e os atalhos anotados"></picture>

1. **Bloco de notas**: escreva as notas do chamado no modelo. <!-- anotação: alvo=#card-ticket; lado=esquerda; ponto=0,0.3 -->
2. **Copiar Texto**: copia as notas para colar no ticket. <!-- anotação: alvo=#btn-copy-tkt; lado=esquerda; ponto=0,0.5 -->
3. **Atalhos**: um clique abre o sistema ou copia o caminho. <!-- anotação: alvo=#app-grid; lado=direita; ponto=1,0.08 -->
4. **Atalho de texto**: mostra um script ou um passo a passo para copiar. <!-- anotação: alvo=#app-grid a.app-block:nth-child(8); lado=baixo; ponto=0.5,1 -->
5. **Modo administrador**: 6 cliques no logo ou no nome. <!-- anotação: alvo=#brand; lado=cima; ponto=0.5,0 -->

O Workpad Engine é um arquivo HTML que junta, em uma tela, os atalhos do dia a dia e um bloco de notas com um modelo. Um clique abre um link, copia um caminho ou mostra um texto para copiar. O envio de uma password temporária por SMS é opcional e vem desligado. Não precisa de instalação nem de servidor.

Funciona como um painel de ferramentas que viaja em um arquivo: quem administra o monta uma vez, e cada pessoa abre a cópia que recebeu.

<details>
<summary>Casos de uso</summary>

| Situação | Como o Workpad Engine ajuda |
|---|---|
| Uma equipe com os mesmos sistemas | Um lugar só para os links, os caminhos e os textos do dia a dia |
| Envio de password por SMS (opcional) | Valida o telefone e as regras da password antes de enviar |
| Rede sem internet (intranet, área de trabalho remota) | Nada é carregado de fora; só o gateway SMS precisa de rede |
| Várias organizações | Cada uma recebe uma cópia com o nome, a cor e os atalhos dela |

</details>

## 2. Para quem é

- **Quem usa:** guarda e abre links, caminhos e textos, com o arquivo que recebeu já configurado.
- **Quem administra:** configura o nome, a cor, as regras, o gateway e os atalhos, e distribui a cópia à equipe.
- **Quem edita o código:** muda o `workpad-engine.html` seguindo as regras do `AGENTS.md`.

Veja também: [`AGENTS.md`](AGENTS.md).

## 3. Stack

HTML, CSS e JavaScript em um único arquivo, o `workpad-engine.html`, sem bibliotecas. Não há manifesto nem gerenciador de pacotes: o próprio arquivo é a aplicação.

## 4. Conceitos

- **Motor:** o arquivo `workpad-engine.html`, de onde saem todas as cópias. Fica com quem administra e não vai para a equipe.
- **Modo administrador:** o modo escondido de quem configura. Liga com 6 cliques seguidos no logo ou no nome, na barra do topo.
- **Visual Builder:** o painel de configuração do modo administrador, como o painel de ajustes de um aparelho.
- **Cópia "Administrador" e cópia "Lite":** as duas formas de exportar a ferramenta configurada. A "Administrador" guarda o modo administrador; a "Lite" sai sem ele, para a equipe.
- **Gateway SMS:** o serviço da organização que recebe o pedido e manda o SMS, como o balcão de um correio.
- **Modo Teste:** simula o envio do SMS sem falar com o gateway, para treinar ou testar.

> [!IMPORTANT]
> **Distribua à equipe só a cópia "Lite".**
> A cópia "Administrador" e o Motor deixam qualquer pessoa que conheça os 6 cliques mudar a configuração.

## 5. Início rápido

1. Abra a cópia que recebeu com um clique duplo: ela abre no navegador.
2. No "Bloco de Notas", escreva as notas do chamado e clique em "Copiar Texto" para levá-las ao ticket.
3. Em "Links úteis", clique em um atalho para abrir o sistema ou copiar o caminho.

Cada abertura começa em branco: nada do chamado anterior fica gravado.

## 6. Usar no dia a dia

### Bloco de Notas

O bloco de notas abre com o modelo da organização, como "Nome:" e "Telefone:". "Copiar Texto" copia as notas, para colar no ticket.

Com o aviso "Antes de começar" ligado no Visual Builder, quem usa confirma primeiro que o ticket já está aberto no sistema, para a hora de abertura ficar no ticket, e não nas notas. O aviso vem desligado.

O Ctrl+A seleciona só o campo em que está o cursor, para os rótulos do modelo ficarem. Para trocar as notas inteiras, cole um texto com todos os rótulos do modelo, na mesma ordem. Ele substitui o bloco, também o que já estava escrito, e o Ctrl+Z não traz o texto anterior de volta.

### Links úteis

Cada atalho abre um endereço, copia um caminho de rede (com "Copiado!") ou mostra um texto formatado, com o "Copiar Conteúdo". O texto de um atalho guarda o que a equipe cola sempre: um script, um passo a passo ou um modelo de documento. Com a "Situação do Ticket" ligada na aba Atalhos do Visual Builder, escreva o número e clique em "Abrir" para ver o ticket no sistema. Ela vem desligada.

Um exemplo de atalho de texto com um script do PowerShell, que mostra quando a password de uma conta foi trocada:

```powershell
Get-ADUser -Identity nome.apelido -Properties PasswordLastSet | Select-Object Name, PasswordLastSet
```

## 7. Configurar e distribuir

1. Abra o Motor servido por um endereço `http://`, como em "Instalar na rede", abaixo.
2. Clique 6 vezes no logo ou no nome, em menos de 3 segundos, para ligar o modo administrador.
3. Clique na engrenagem ("Visual Builder"), na barra do topo, e configure as abas.
4. Clique com o botão direito em cada atalho de "Links úteis" e escolha "Editar conteúdo" para mudar o nome, o tipo e o endereço. Um clique no lugar vazio, depois do último, cria o próximo. Arraste um atalho para mudar o lugar dele.
5. Clique no disquete ("Exportar Versão") e escolha a cópia "Administrador" ou a "Lite".

Para sair do modo administrador, clique 3 vezes no logo ou no nome em menos de 1 segundo. Cada exportação também o desliga.

| Aba | O que configura |
|---|---|
| Interface | A cor principal, a cor do texto sobre ela, as três partes do nome e o rodapé (`{year}` vira o ano corrente) |
| Bloco de Notas | O card e o título dele, o aviso "Antes de começar" e os textos dele, a edição, os campos "Título" e "Solução", a área de rascunho e o modelo |
| Atalhos | O card e o título dele, o link do portal, a "Situação do Ticket" e os textos dela, e o endereço dos tickets, fora da "Lite" |
| Password | O card "Envio por SMS" e o título dele, as regras da password, o telefone, o SMS e o gateway, fora da "Lite" |

As opções de um interruptor desligado ficam escondidas até ele ser ligado, e o valor delas continua gravado.

Sem endereço no "Link do portal", o globo do card não faz nada.

<details>
<summary>O menu do clique direito</summary>

O clique direito em um atalho abre "Visualizar", também na "Lite": o texto, o endereço ou o caminho do atalho, para ler e copiar. No modo administrador, o menu tem ainda "Editar conteúdo", "Tipo", "Trocar ícone", "Renomear", "Duplicar" e "Eliminar", que apaga na hora. "Trocar ícone" dá 16 ícones, para qualquer tipo, e "Padrão do tipo" volta ao ícone do tipo. O F2 também renomeia o atalho. No modo administrador, o clique em um atalho faz o mesmo que fora dele, e o clique no lugar vazio cria um atalho. No lugar vazio e na área livre do card, o menu tem "Adicionar atalho", e no título de um card, "Renomear". Fora dos atalhos, o clique direito não abre menu, a não ser em um campo de texto; o Shift + clique direito abre o do navegador.

</details>

Com um card desligado, o card dos atalhos ocupa o espaço dele, e os atalhos enchem a largura do card. Sozinho, o card dos atalhos ocupa a tela inteira. Sem o card dos atalhos, os outros dividem a largura.

O arquivo exportado leva o nome, o perfil e a hora no nome: `WORKPAD-ENGINE-LITE-14h32m-03-dez-2026.html`.

<details>
<summary>O que cada cópia leva</summary>

| Cópia | Modo administrador | Endereços do gateway e do ticket | Para quem |
|---|---|---|---|
| Motor | Sim | Sim | Quem administra o sistema |
| "Administrador" | Sim | Sim | Outros administradores, ou no lugar do Motor, como cópia de segurança |
| "Lite" | Não | Não; os valores ficam gravados | A equipe |

Uma cópia "Lite" pode sair do Motor ou de uma cópia "Administrador".

</details>

<details>
<summary>Usar o envio de password por SMS</summary>

O card "Envio por SMS" vem desligado. Ligue-o no Visual Builder, aba Password, e configure o gateway na mesma aba ("Ligar ao gateway SMS", abaixo); a cópia "Lite" não tem esses campos.

1. Preencha o telefone; o ponto ao lado fica verde quando o número tem o formato certo.
2. Preencha a password temporária; as regras aparecem embaixo do campo.
3. Confira, na dica embaixo dos campos, o endereço que vai ao gateway.
4. Clique em "Enviar SMS".

O botão mostra o resultado: "Erro ao enviar o SMS.", "Enviado com sucesso!" ou "Enviado sem confirmação" (o gateway não respondeu a tempo, e o SMS pode ter saído). O relógio no canto do card abre o histórico da sessão, com um ponto verde, amarelo ou vermelho em cada envio.

O SMS abre no modo livre, com uma caixa de texto: a mensagem é só o que a pessoa escreve. O cadeado volta ao modelo, com o telefone e a password.

O ponto do estado, no card "Envio por SMS", diz se o gateway respondeu ao abrir a página: verde, "Conectado"; vermelho, "Sem resposta"; amarelo, "HTTP em página HTTPS". Sem gateway, o botão do Modo Teste aparece na barra do topo: com ele ligado, o envio é simulado.

</details>

<details>
<summary>Ligar ao gateway SMS</summary>

Vale só com o card "Envio por SMS" ligado.

O "Enviar SMS" faz um pedido GET ao endereço do gateway, com dois parâmetros, escritos assim, com maiúscula:

```text
<URL do gateway>?Numero=912345678&Mensagem=A%20sua%20password%20tempor%C3%A1ria%20%C3%A9%3A%20Xk9%23mP!
```

- **Numero:** o telefone, como foi escrito.
- **Mensagem:** o modelo do SMS mais a password, codificados para o endereço. Um `#` vira `%23`, e uma letra com acento, `%C3%A1`.

O pedido não lê a resposta do gateway: o botão mostra "Enviado com sucesso!" quando o pedido chega, e "Enviado sem confirmação" quando passa o tempo limite (8 segundos no padrão).

O estado do gateway é medido só ao abrir a página, pelo endereço de verificação; no Motor e na cópia "Administrador", também ao mudar um dos dois endereços. Um gateway que cai depois continua "Conectado" até a página abrir de novo.

</details>

<details>
<summary>Acentos e o tamanho do SMS</summary>

O gateway decide como manda a mensagem. Com só letras sem acento, números e símbolos básicos, cabem 160 caracteres (GSM-7). Uma letra fora desse alfabeto, como `ã` ou `ç`, faz o gateway usar 70 caracteres (UCS-2) ou trocar a letra pela sem acento.

A ferramenta conta como 70 qualquer letra com acento, para a mensagem nunca passar de um SMS. Com a opção "Remover acentos", na aba Password, ela tira os acentos antes de enviar, e o resultado não depende do gateway.

Para conhecer um gateway novo, envie no modo livre esta mensagem e compare com o que chega:

```text
TESTE GSM: é è à ù ì ò Ç ç ã õ á í ó ú â ê ô ñ ü FIM
```

No gateway de referência, medido em 11 de maio de 2026, `é`, `è`, `à`, `ù`, `ì`, `ò` e `Ç` chegaram iguais; `ç`, `ã`, `õ`, `á`, `í`, `ó`, `ú`, `â`, `ê` e `ô` perderam o acento; `ñ` virou `?`, e `ü`, `~`.

</details>

> [!CAUTION]
> **Uma mudança feita à mão em uma cópia exportada se perde.**
> Mude sempre o Motor e exporte de novo: a próxima exportação sai do Motor.

<details>
<summary>Guardar e importar a configuração</summary>

O botão "Configuração", na barra do topo do modo administrador, guarda os valores da cópia em uma página `.html`. Ela leva os campos do Visual Builder, as cores, o portal e os atalhos, com os textos. A página se lê no navegador, e um clique em um valor copia esse valor.

1. Ligue o modo administrador e clique em "Configuração".
2. Clique em "Exportar configuração". O arquivo sai com o título, "configuracao" e a hora no nome.
3. Em outro Motor, clique em "Configuração" e em "Importar configuração", e escolha o arquivo.
4. Confira o Visual Builder e os atalhos, e exporte a cópia.

A importação preenche os campos e os atalhos, sem exportar nada. Um arquivo guardado por uma cópia anterior à 1.0.0 também se importa. A página do antigo "Gerar Workflow" não se importa, porque não leva os dados.

</details>

<details>
<summary>Instalar na rede</summary>

| Onde | Como | O que muda |
|---|---|---|
| Arquivo no computador | Clique duplo no `.html` | A cópia exportada sai do estado da página, e "Copiar Conteúdo" copia sem formatação |
| Servidor local | `python -m http.server 8080` na pasta, e `http://localhost:8080/workpad-engine.html` | A cópia exportada sai igual ao arquivo; recomendado para configurar |
| Intranet (IIS, Apache, Nginx) | Sirva o `.html` como arquivo estático | Com HTTPS, "Copiar Conteúdo" mantém a formatação |
| Área de trabalho remota | Abra a cópia no navegador da máquina remota | A área de transferência entre as máquinas segue a política do servidor |

A página e o gateway precisam do mesmo protocolo: com a página em HTTPS e o gateway em HTTP, o navegador recusa o envio, e o ponto fica amarelo ("HTTP em página HTTPS").

</details>

<details>
<summary>Cabeçalhos HTTP recomendados</summary>

O arquivo já traz uma CSP em uma `<meta>`. Em um servidor, acrescente estes cabeçalhos, com o endereço do seu gateway:

```text
Content-Security-Policy: default-src 'self' blob: data:; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src blob: data:; connect-src 'self' https://sms.exemplo.invalid
X-Content-Type-Options: nosniff
```

O `unsafe-inline` é necessário porque todo o código está dentro do arquivo.

</details>

Veja também: [`design-tokens.md`](design-tokens.md), seção "Tokens do Quine", com cada configuração e o valor padrão.

## 8. Privacidade

- **O que vai para a rede:**
  - com o card "Envio por SMS" ligado, a cada abertura, um pedido ao endereço de verificação do gateway;
  - a cada envio de SMS, o telefone e a mensagem, com a password, no endereço do pedido ao gateway;
  - ao abrir um ticket, o número dele, no endereço do sistema de tickets, em uma nova aba.

  Mais nada: nada é carregado de fora, e não há telemetria. Sem o card do SMS, a página não chama o gateway.
- **O que fica gravado:** só o tema escolhido, no armazenamento local do navegador. As notas, o histórico do SMS e o modo administrador ficam na memória da página e se perdem ao fechar.

> [!CAUTION]
> **A password vai no endereço do pedido.**
> O endereço completo pode ficar nos registros do gateway e dos proxies da rede. Use o gateway só por HTTPS e confira quem lê esses registros.

Os endereços do gateway e dos tickets ficam gravados nas cópias exportadas, também na "Lite", e no arquivo da configuração: quem abrir o código do arquivo os vê.

Veja também: [`AGENTS.md`](AGENTS.md), seção "Armazenamento do navegador".

## 9. Limitações conhecidas

| Limitação | Detalhe |
|---|---|
| Estado do gateway | É medido só ao abrir a página. Um gateway que cai depois continua "Conectado". |
| Envio sem confirmação | O pedido não lê a resposta do gateway. "Enviado com sucesso!" quer dizer que o pedido saiu, e não que o SMS chegou. |
| Até 70 atalhos | Os lugares de atalho são 70, fixos. |
| Sem memória entre aberturas | As notas e o histórico do SMS se perdem ao fechar a página. |
| Arquivo aberto do computador | A cópia exportada sai do estado da página, e uma extensão do navegador pode entrar nela. Sirva o Motor por `http://` para exportar. |
| Copiar com formatação | O "Copiar Conteúdo" do texto de um atalho mantém a formatação só em HTTPS ou em `localhost`; no resto, copia o texto simples. |

<details>
<summary>Outras limitações</summary>

| Limitação | Detalhe |
|---|---|
| Firefox antes da 126 | Em telas largas, a interface não cresce com a tela. |
| Editor de texto com zoom alto | Em uma área de trabalho remota com mais de 125%, a barra do editor pode sair da tela. Edite a 100%. |
| Um idioma | A interface é em português neutro. Para outro idioma, é preciso mudar o Motor. |
| Leitores de tela | Não foram testados. |

</details>

## 10. Resolução de problemas

| Sintoma | Causa | Solução |
|---|---|---|
| O "Enviar SMS" não fica ativo | O gateway não respondeu, ou o telefone, a password ou o tamanho da mensagem não passam nas regras | Confira os pontos ao lado dos campos e o contador. Sem gateway, ligue o Modo Teste. |
| O ponto fica amarelo ("HTTP em página HTTPS") | A página está em HTTPS, e o gateway, em HTTP | Sirva os dois com o mesmo protocolo. |
| O botão de exportar sumiu | Cada exportação desliga o modo administrador | Ligue-o de novo com os 6 cliques. |
| A cópia exportada não tem a configuração | A exportação saiu antes de a página terminar de carregar | Espere a página carregar e exporte de novo, com o Motor servido por `http://`. |
| A exportação não começa | Um erro no código do export | Abra as ferramentas do navegador (F12), na aba Console, e procure o erro. |
| "Copiar Conteúdo" copia sem formatação | A página não está em HTTPS nem em `localhost` | Sirva a página por HTTPS. |

<details>
<summary>Como confirmar a causa</summary>

- **O gateway:** abra as ferramentas do navegador (F12), na aba Rede, e veja o pedido ao endereço de verificação.
- **Uma configuração que não entrou:** abra a cópia exportada em um editor de texto e procure a linha `const TOKEN_...` da configuração.
- **Um erro em uma cópia "Lite":** na aba Console, um `Cannot read properties of null` indica um código que lê um campo do Visual Builder, que a "Lite" não tem.

</details>

## 11. Perguntas frequentes

**Posso distribuir a cópia "Administrador" à equipe?**
Não é recomendado. Quem conhecer os 6 cliques muda a configuração; distribua a "Lite".

**A cópia "Administrador" é maior que o Motor?**
Não, tem quase o mesmo tamanho: sai com tudo o que o Motor tem, e com os valores gravados. A "Lite" é a menor das três, porque sai sem o modo administrador e sem os campos dos endereços.

**O que acontece com 6 cliques em uma cópia "Lite"?**
Nada: ela sai sem o modo administrador.

**Por que a cópia "Lite" leva os endereços do gateway?**
O envio do SMS precisa deles. A "Lite" não tem como mudá-los, mas quem abrir o código do arquivo os vê.

**Posso abrir várias cópias ao mesmo tempo?**
Sim. Cada arquivo é independente e não grava nada além do tema.

**O SMS chega com caracteres especiais na password?**
Sim. A mensagem vai codificada no endereço, e o gateway recebe o texto original. O acento depende do gateway (seção 7, "Acentos e o tamanho do SMS").

## 12. Requisitos

**Versão:** 1.0.0. As mudanças de cada versão estão no [CHANGELOG.md](CHANGELOG.md).

- **Navegadores:** Chrome, Edge e Firefox 126 ou mais novo, no computador.
- **Sistemas:** Windows, macOS e Linux, com um desses navegadores.
- **Instalação:** nenhuma. A internet só é usada para chegar ao gateway SMS e ao sistema de tickets.
- **Copiar com formatação:** página em HTTPS ou em `localhost`.

As versões testadas de cada navegador estão no changelog.

<details>
<summary>Acessibilidade</summary>

Medido com o Playwright, no Edge, no Chrome, no Firefox e no WebKit, o motor do Safari.

- **Teclado:** o Tab alcança todos os controles, também a aba aberta do Visual Builder, os cartões de exportação e as cores do editor. O Enter e o Espaço os ativam, e nas abas do Visual Builder as setas trocam a aba. O modo administrador liga só com o mouse. A ordem dos atalhos muda só pelo arrasto, com o mouse ou o dedo.
- **Janelas:** ao abrir o Visual Builder ou a exportação, o foco fica no botão de trás; o Tab segue para dentro da janela.
- **Foco visível:** um contorno de 2 px, afastado 2 px.
- **Contraste:** o texto tem pelo menos 4,5:1 nos dois temas, com a cor principal padrão. A exceção é o "Enviado com sucesso!", em branco sobre o verde, com 3,30:1.
- **Ampliar:** o Ctrl + do navegador e o tamanho de letra escolhido aumentam o texto.
- **Leitores de tela:** não testados. Os campos e os botões só com ícone têm nome para o leitor de tela.

</details>

## 13. Estrutura de arquivos

```text
workpad-engine/
├── workpad-engine.html            ← o Motor; não vai para a equipe
├── index.html                     ← entrada do GitHub Pages; abre o Motor
├── README.md                      ← este guia
├── AGENTS.md                      ← regras para quem edita o projeto
├── CHANGELOG.md                   ← as versões, da mais nova à mais antiga
├── design-tokens.md               ← os tokens visuais e os do Quine
├── .gitattributes                 ← fim de linha LF em qualquer computador
├── .gitignore                     ← pastas locais das ferramentas de IA
├── docs/images/                   ← o logo e as imagens deste README
└── LICENSE                        ← licença MIT
```

Para a equipe, basta uma cópia "Lite", exportada do Motor. Os outros arquivos são a documentação e as ferramentas do projeto.

## 14. Arquitetura

Esta seção é para quem edita o código.

### O arquivo único

```text
workpad-engine.html
│
├── <head>
│   ├── <meta> da CSP     → o que a página pode carregar
│   ├── kit do aplicativo → favicon, ícones e manifest embutidos
│   └── <style>           → tokens, temas, moldura, cards e modais
│
├── <body>
│   ├── #theme-init       → liga o tema escuro antes da primeira pintura
│   ├── #sys-logger       → os logs do console
│   ├── Barra do topo     → logo, nome e ações
│   ├── Cards             → Bloco de Notas, Envio por SMS, Links úteis
│   ├── Rodapé            → o texto do rodapé
│   └── Janelas           → Visual Builder, editor, foco, exportação, texto,
│                           configuração
│
└── #core-script — IIFE
    │
    ├── TOKEN_*           → a configuração que o export grava
    ├── PRISTINE_HTML     → o próprio arquivo, lido ao abrir
    ├── integ             → os campos dos endereços ou os tokens
    ├── Gateway SMS       → verificação, envio, Modo Teste e histórico
    ├── Bloco de notas    → o modelo, a confirmação e a cópia
    ├── renderApps()      → a grade dos atalhos
    ├── Editor            → o texto formatado dos atalhos, em Base64
    ├── Admin Gate        → liga o modo administrador, com 6 cliques
    ├── Visual Builder    → o painel de configuração
    ├── Configuração      → guarda e importa os valores, em uma página
    └── exportFile()      → grava a cópia "Administrador" ou a "Lite"
```

A configuração são 47 tokens principais + 420 tokens de apps, 6 para cada um dos 70 atalhos. Os blocos que cada cópia remove ficam entre marcadores de comentário, e as regras deles estão no `AGENTS.md`.

### Componentes

<!-- diagrama: forma=componentes; saida=docs/images/architecture-components.svg; cor=#666666
grade: Usam a rede
  Verificação | com o card do SMS
  Envio por SMS | envia a password
  Links úteis | abrem os atalhos
  Ticket | abre o sistema
destino: Rede da organização | gateway SMS, tickets e sistemas
cadeia: Administração
  Admin Gate | 6 cliques no logo | ícone=lock-open
  Visual Builder | edita os tokens | ícone=settings
  `TOKEN_*` | configuração
fila: Exportação
  Admin | mantém o admin | ícone=shield-check
  Lite | sem o admin | ícone=user
  Quine | autocópia | ícone=copy-plus
liga: TOKEN_* -> Quine
-->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-components-dark.svg"><img src="docs/images/architecture-components.svg" alt="Componentes: a verificação, o envio de password, os atalhos e o ticket usam a rede da organização; o Visual Builder edita os TOKEN_* do export."></picture>

### Fluxo do export

<!-- diagrama: forma=fluxo; saida=docs/images/architecture-export.svg; cor=#666666
passo: Exportar | clique do admin | ícone=upload
passo: `pristinePromise` | ao abrir o arquivo
decisão: `fetch` | lê o próprio arquivo?
  sim: HTML original | limpo
  não (file://): `outerHTML` | a página aberta | tracejado
passo: `toJsString()` | troca os TOKEN_*
decisão: perfil | qual cópia?
  Export Admin | mantém ADMIN_* | ícone=shield-check
  Export Lite | remove ADMIN_* | ícone=user
fim: Download | `workpad-engine.html` | ícone=download
-->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-export-dark.svg"><img src="docs/images/architecture-export.svg" alt="Fluxo do export: lê o próprio arquivo, troca os TOKEN_* e tira os blocos de administração da Lite."></picture>

Veja também: [`AGENTS.md`](AGENTS.md), seções "Regras" e "Fechar uma versão".

## 15. Contribuição

Projeto pessoal, sem contribuições externas (nem issues nem pull requests); a licença MIT permite usar e adaptar em um fork.

## 16. Licença

© 2026 Workpad Engine · [Diogo Carvalho](https://diogocarvalhoinfo.com) · [GitHub](https://github.com/diogocarvalhoinfo)

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para os termos completos.
