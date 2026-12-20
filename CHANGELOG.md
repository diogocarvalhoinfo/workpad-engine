# Changelog

As versões do projeto, da mais nova para a mais antiga.

Cada entrada diz o que mudou, por que mudou e o impacto real.

## [Unreleased]

### Corrigido

- **O modo compacto liga só com 640 px de altura ou menos.** Antes, ligava com 700 px. Em uma tela de 1920 × 1080 com o Windows a 125%, a barra de favoritos do navegador fazia a altura cair abaixo de 700 px. O logo encolhia e os atalhos ficavam apertados, e só o zoom de 90% resolvia. Medido em 641 px: a página não rola e o logo fica com 48 px. A tela de 1280 × 633 continua no compacto.
- **O branco do logo é o `#e4e4e4` em todo lugar.** No tema escuro, o favicon, o cartão de Download e os ícones do app usam a cor do texto, como a barra do topo. Os quatro ícones do app saem do SVG do favicon, no fundo e na posição do capture-engine.

## [1.1.0] - 2026-12-20

Teste no navegador (`AGENTS.md`, seção 5): feito pelo agente com o Playwright, por `http`, no Edge, no Chrome, no Firefox e no WebKit, com 12 PASS em cada um. São os mesmos itens da 1.0.0. Os fluxos do `validate.sh` passaram nos 4 navegadores. Não testados: a colagem no destino real, que o dono faz à mão, e a cópia com formatação em HTTPS.

### Adicionado

- **O Copiar pede os campos de um texto.** Um texto com campos entre chaves, como `{nome}` e `{número}`, pede cada campo uma vez antes de ser copiado; um caminho sem chaves é copiado na hora, como antes. Funciona também na "Lite". (D-0048)
- **"Ao clicar" no atalho Texto.** No painel, "Abrir a janela" mantém o clique de hoje, e "Copiar direto" copia o texto formatado no clique e mostra "Copiado!" no atalho, sem abrir a janela. A escolha passa pelas duas cópias e pela configuração, no token novo `TOKEN_APP_n_ACTION`; uma cópia ou uma configuração anterior mantém o clique de antes. (D-0053)
- **"Visualizar" no clique direito de um atalho, também na "Lite".** Mostra o texto, o endereço ou o caminho, para ler e copiar; em um link, "Abrir" abre o endereço, e no modo admin "Editar" abre o painel. O menu passou do bloco `ADMIN_JS` para o núcleo. (D-0050)
- **Renomear, mudar o tipo e adicionar um atalho pelo clique direito, no modo admin.** O menu tem "Visualizar", "Editar conteúdo", "Tipo", "Trocar ícone", "Renomear", "Duplicar" e "Eliminar". O F2 também renomeia, no lugar. O lugar vazio e a área livre do card têm "Adicionar atalho", e o título de um card, "Renomear", que grava no campo do Visual Builder. O submenu "Tipo" troca entre Link e Copiar na hora e abre o painel para os outros tipos. O menu e o submenu seguem os do capture-engine, com as setas, o Esc e o Tab. (D-0045)
- **"Trocar ícone" no menu de um atalho, com 16 ícones para qualquer tipo.** "Padrão do tipo" volta ao ícone do tipo, e o escolhido tem o anel da cor escolhida. O ícone fica no `TOKEN_APP_n_ICON`, nas duas cópias, e na configuração exportada; a importação aceita só um ícone da lista, e um arquivo anterior importa com o padrão. (D-0046)

### Modificado

- **O painel de um atalho ficou mais simples.** Os campos têm a mesma ordem em todo tipo: nome, tipo e conteúdo. O rótulo diz o que o conteúdo é ("Endereço", "Caminho ou texto" ou "Texto"), e o editor do texto fica no próprio painel, sem o passo "Concluir Edição". O Copiar aceita várias linhas. Trocar o tipo leva o conteúdo junto: um texto vira texto puro, linha a linha, e um caminho vira texto. Antes, o conteúdo do tipo anterior se perdia ao aplicar. (D-0052)
- **As linhas de um texto colado no destino ficam iguais às que o destino cria com o Enter.** Na cópia, cada linha vai sem estilo próprio, e o destino lhe dá a linha dele; no editor e no "Visualizar", as linhas ficam sem espaço entre elas. A linha em branco, o negrito, a cor, as listas e as imagens ficam. Antes, os parágrafos e as quebras de linha chegavam com espaços diferentes. Medido no Word: 0 pt antes e 8 pt depois, igual à linha do Enter, contra 5 e 5 antes. (D-0051)
- **Os atalhos de fábrica têm cada um o próprio ícone, e o "Arquivo" passa a "Arquivo morto".** Painel, Wiki, Documentos, Modelos, Relatórios, Arquivo morto e Reparar sistema. O globo deixa de ser o ícone fixo do 1.º lugar; uma cópia antiga com o globo o mantém como ícone escolhido. (D-0046)
- **No modo admin, o clique em um atalho faz o mesmo que fora dele.** Ele abre o link, copia o caminho ou mostra o texto, e quem administra vê o comportamento real. O painel abre pelo clique direito, "Editar conteúdo", e o clique no lugar vazio cria um atalho. (D-0045)
- **Os ícones dos tipos Link, Copiar e Texto seguem o desenho atual do Lucide.** São o `external-link`, o `copy` e o `file-text` da versão 1.47.0, os mesmos do seletor de ícones desta versão. Antes, eram os desenhos antigos, com outra forma de seta e de folha. Medido no Edge, em 1536 × 777, nos dois temas: só a fila dos ícones muda.
- **Os diagramas da Arquitetura não usam mais a cor de destaque.** O bloco Quine perde a borda nos componentes, e só o Download do fluxo do export fica com a cor do projeto, o cinza. Os textos do fluxo seguem os do capture-engine. Segue a decisão D-0077 do repositório de referência. Pedido do dono.

### Removido

- **O tipo "Oculto" sai da edição de um atalho.** O "Eliminar" faz o que ele fazia. Um atalho oculto de uma cópia antiga continua escondido, aparece no modo admin e mostra o tipo "Oculto" só para ele. (D-0047)

## [1.0.0] - 2026-12-02

Primeira versão pública. Um bloco de notas com o modelo da equipe e atalhos para abrir, copiar e colar, em um único arquivo HTML que funciona sem internet.

Teste no navegador (`AGENTS.md`, seção 5): feito pelo agente com o Playwright, por `http`, no Edge 158, no Chrome, no Firefox e no WebKit, com 12 PASS em cada um. O Admin Gate liga e desliga, e a cópia "Administrador" abre com as 4 abas e os endereços do gateway e do ticket. Ela guarda o título e um atalho, e um novo export dela abre sem erro. A "Lite" abre sem erro, ignora os 6 cliques, copia, abre o texto de um atalho, mostra o ano e simula o envio no Modo Teste. Não testados: o editor de texto, o modo de foco e a cópia com formatação em HTTPS.

### Adicionado

- **Bloco de notas** com o modelo da equipe e o "Copiar Texto". Um texto colado com todos os rótulos do modelo substitui o bloco inteiro. (D-0025)
- **Até 70 atalhos** de link, de caminho para copiar e de texto formatado, com o tooltip do nome cortado. No modo admin, os atalhos mudam de lugar pelo arrasto, e o menu do clique direito os duplica e os elimina. (D-0022, D-0033, D-0034, D-0036, D-0042)
- **Visual Builder** com uma aba por card (Interface, Bloco de Notas, Atalhos e Password), e as cópias "Administrador", completa como o Motor, e "Lite". (D-0030, D-0044)
- **Exportar e importar a configuração**, em uma página que se lê e se copia. A importação aceita também o arquivo exportado por uma cópia anterior a esta versão. (D-0026, D-0039)
- **Envio de password por SMS**, opcional e desligado. Sem o card, a página não chama o gateway. (D-0021)
- **Temas claro e escuro**, o teclado em toda a página e o tooltip do app nos botões só com ícone. (D-0017, D-0035)
- **Página no GitHub Pages**, que abre o arquivo no navegador, e a release com o `workpad-engine.html`.
