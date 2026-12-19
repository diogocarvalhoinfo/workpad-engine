# Changelog

As versões do projeto, da mais nova para a mais antiga.

Cada entrada diz o que mudou, por que mudou e o impacto real.

## [Unreleased]

### Modificado

- **Os ícones dos tipos Link, Copiar e Texto seguem o desenho atual do Lucide.** São o `external-link`, o `copy` e o `file-text` da versão 1.47.0, os mesmos do seletor de ícones desta versão. Antes, eram os desenhos antigos, com outra forma de seta e de folha. Medido no Edge, em 1536 × 777, nos dois temas: só a fila dos ícones muda.
- **Os diagramas da Arquitetura não usam mais a cor de destaque.** O bloco Quine perde a borda nos componentes, e só o Download do fluxo do export fica com a cor do projeto, o cinza. Os textos do fluxo seguem os do capture-engine. Segue a decisão D-0077 do repositório de referência. Pedido do dono.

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
