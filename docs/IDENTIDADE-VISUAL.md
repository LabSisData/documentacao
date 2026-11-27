# Identidade visual do LSD

A home é a referência cromática. Sistemas existentes mantêm marca, layout, fontes, componentes e fluxo de trabalho. A SIENA, por exemplo, precisa continuar legível durante lançamentos e conferências.

![Paleta de referência](../assets/paleta-lsd.svg)

| Token | HEX | Uso |
|---|---|---|
| navy | #111B34 | Header, sidebar, hero |
| papel | #F6F4F1 | Fundo claro |
| dourado | #FFB000 | CTA, seleção, hover em escuro |
| footer | #1A2140 | Rodapé |
| superfície | #FFFFFF | Cards, formulários |
| texto | #1F2933 | Texto principal |
| muted | #45536A | Texto secundário |
| on-dark | #C4CCDA | Texto secundário em escuro |
| border | #DCE1E8 | Divisores |
| control | #80899B | Contornos de controles |
| link | #17447B | Links em claro |
| azul | #2E5AA7 | Informação |
| azul claro | #86C5FF | Apoio em escuro |
| foco | #3270D2 | Foco em claro |
| tint | #E4ECF8 | Fundo informativo |
| gold-ink | #694500 | Aviso em fundo claro |

Fontes: [styles.css](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/css/styles.css), [home.css](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/css/home.css) e [siena.css](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/siena/static/siena.css). A SIENA conserva verde semântico #17634D, vermelho #A43D35, seleção #243650 e system-ui. O portal usa Montserrat. Não trocar fontes de aplicações existentes automaticamente.

Contraste mínimo: 4,5:1 para texto comum, 3:1 para texto grande e controles aplicáveis. Não usar dourado puro como texto sobre branco. Mantenha foco, rótulos, zoom, responsividade e impressão.

## Home e navegação

![Home do LSD, referência visual](../assets/capturas/lsd-home.webp)

Navbar transparente no topo da hero, sólida navy ao rolar. Título, foto real e CTAs; seção seguinte clara. Preserve navegação, links, equipe, conteúdo e proporções. Use hierarquia clara, contraste e componentes coerentes com a identidade institucional. O sistema operacional mantém sidebar, formulários, tabelas e hierarquia próprios.

## Footer e ondas

![Rodapé do portal, referência visual](../assets/capturas/lsd-footer.webp)

O footer do portal contém marca, navegação, contato institucional, pinguim, copyright, créditos e privacidade. Preserve a ordem dos autores: Bryan William, Heitor Martins e Mário Gabriel. Links têm hover dourado e foco visível. Cada sistema mantém seus próprios autores; não copiar créditos do portal.

Código: [index.html](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/index.html), [styles.css](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/css/styles.css), [home.css](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/css/home.css). A onda usa viewBox 1200×120 e preserveAspectRatio="none". A SIENA usa [base.html](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/siena/templates/base.html), duas camadas com viewBox 1200×72, marca SIENA e links autenticados Primeiros passos e Créditos.

![Curvas originais](../assets/ondas-comparacao.svg)

Preencha a onda com a cor da seção seguinte; teste a junção em 390, 768, 1366 e 1920 px. Não deixar faixa branca/preta, scroll lateral ou decoração interceptando eventos. Preserve a geometria do componente.

## Robô escondido

![Robô original em composição estática](../assets/mascote-robo.svg)

A ordem de pintura é cabeça, onda e luvas. Os olhos acompanham o ponteiro em coordenadas SVG. Use IDs exclusivos para gradientes, recortes e hrefs em cada instância. A cabeça deve ficar parcialmente oculta; as luvas apoiam-se na borda. Não inventar barras artificiais nem recortar capacete ou gorro com overflow inadequado.

A biblioteca [componentes/mascote](../assets/componentes/mascote/) contém HTML, CSS e JS originais. Adapte caminhos e tokens --lsd-navy, --lsd-paper, --lsd-robo-x e --lsd-robo-size. Carregue JS com defer; em conteúdo dinâmico, dispare lsd:projeto-rendered depois da inserção. Use aria-hidden, pointer-events:none, movimento reduzido e repouso sem mouse. No perfil natalino, a montagem ocorre em .perfil-info-barra, não em .perfil-capa; corte y=76/128. Fontes: [peek.js](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/js/christmas/peek.js), [christmas.css](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/src/css/christmas.css).

## Natal

![Recursos da edição natalina](../assets/natal-assets.webp)

Ramo de pinheiro com laço no canto, três bolas suspensas, gorros, gelo nos CTAs/cards selecionados, luzes quentes na onda do footer e neve adaptativa onde não prejudica a operação. Preserve QR codes, leitura, formulários, ações de exclusão e backup. O portal mantém as páginas originais.

Tema inicialmente desativado; modos ativado, desativado e automático (padrão 01/12–06/01, inclusive, America/Fortaleza). Prévia isolada do estado global. Carregar CSS/JS/arte sob demanda e limpar timers, observers, listeners e canvas ao desligar. Respeitar movimento reduzido e aba oculta.

![Protótipo funcional do Grinch](../assets/capturas/siena-grinch-prototipo.webp)

Na SIENA, Grinch sazonal no card Acessos rápidos, com SVG próprio, gorro e mãos sobre borda real. Código em [static/js/christmas](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/siena/static/js/christmas/) e [static/css/christmas](https://github.com/LabSisData/SIENA/blob/9863802daf2efac433ab32031561cce853d80cc5/flask_app/siena/static/css/christmas/). A imagem é do protótipo, não da produção. O personagem decorativo não usa câmera.

## Marca e favicon

![Logo do LSD](../assets/logo-lsd.png)

Cada sistema usa a própria logo sem distorção. Favicon quadrado 96×96, alternativas 48/192, ICO 16/32/48, Apple Touch Icon 180 e logo 512. URLs estáveis; não mudar favicon em datas sazonais. OG real para páginas públicas elegíveis. [SEO do portal](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/SEO-IDENTIDADE-INSTITUCIONAL.md).

Antes de aprovar, compare capturas antes/depois com os mesmos dados sintéticos e viewport. Teste teclado, foco, contraste, zoom 200%, recorte, menus, formulários, impressão e estados. Para Natal, testar ligado/desligado, agendamento, prévia, animações desligadas e falha no download de assets. Não tratar ilustração como evidência de execução.

## Aplicação em novos produtos

Defina tokens de cor, tipografia, espaçamento, foco e estados em um único módulo de tema. Em aplicativos nativos, traduza os mesmos tokens para os recursos de tema da plataforma. Respeite área segura, navegação do sistema, tamanhos de toque e ampliação de texto. Use a marca própria no ícone de instalação; forneça variantes adequadas à plataforma. Ondas, footer e mascotes são componentes opcionais quando o contexto permite, sem comprometer o fluxo operacional. Consulte [novos sistemas](NOVOS-SISTEMAS-E-APLICATIVOS.md).
