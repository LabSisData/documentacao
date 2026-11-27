# LSD 2.0 — Especificação-Mestre de Produto, Design e Engenharia

> Arquivo histórico de 15/11/2026. Consulte o [manual vigente](sistemas/LSD-SITE.md), a [identidade visual](IDENTIDADE-VISUAL.md) e o [padrão geral](LSD-PADRAO-GERAL-DE-SISTEMAS.md). O plano de redesign descartado em 22/11, o lince 3D e as propostas não aprovadas não autorizam alterações. O conteúdo abaixo foi preservado como registro histórico.

**Projeto:** LSD-SITE — Laboratório de Sistemas e Dados (IFCE Campus Maranguape)  
**Conceito:** LSD 2.0 — O Laboratório Vivo  
**Versão desta especificação:** 1.0  
**Data de consolidação:** 15/11/2026  
**Site:** https://lsd.maranguape.ifce.edu.br/  
**Código:** https://github.com/LabSisData/LSD-SITE  
**Documentação:** https://github.com/LabSisData/documentacao  
**Público:** desenvolvedores humanos, agentes FCC/Codex, auditores, designers e responsáveis institucionais.

> **Objetivo deste documento:** servir de modelo normativo para construir, revisar e manter TODAS as páginas do LSD-SITE. Nenhuma página deve ser concebida como produto visual independente. O portal é um único sistema institucional com apresentação pública, central de projetos e área de trabalho.

> **Importante sobre verificação:** o documento consolida decisões tomadas no planejamento do LSD 2.0 e uma inspeção de arquivos da branch principal do repositório LSD-SITE. Não comprova que as funcionalidades futuras foram implementadas, que o ambiente em produção usa a mesma revisão ou que o site já está em conformidade legal. As alterações em curso nos terminais FCC/Codex podem ser mais recentes que a base inspecionada.

---

## 0. Como interpretar este padrão

### 0.1 Vocabulário obrigatório

- **EXISTENTE / CONFIRMADO:** identificado em arquivos do repositório principal consultado na elaboração; requer reteste antes de considerar operacional em produção.
- **PADRÃO DEFINIDO:** decisão de produto, UI/UX, engenharia ou segurança a seguir a partir desta versão.
- **A IMPLEMENTAR:** requisito ainda não comprovado no código consultado.
- **CONDICIONAL:** aplicar somente se a funcionalidade, tecnologia ou necessidade existir.
- **VALIDAÇÃO INSTITUCIONAL:** precisa de aprovação, informações ou autorizações fornecidas pelo laboratório/IFCE.
- **GATE:** condição verificável que impede avanço/publicação se não for atendida.

### 0.2 Hierarquia de decisões

1. Segurança, proteção de dados, acessibilidade, legislação aplicável e disponibilidade das funções essenciais.
2. Integridade de dados, contratos existentes, compatibilidade com o sistema em operação.
3. Identidade e padrões deste documento.
4. Funcionalidade e usabilidade de cada página.
5. Animações, efeitos visuais e detalhes cosméticos.

Ao identificar conflito entre a especificação e o sistema real, **não quebrar a aplicação para seguir o desenho**: registrar a divergência, propor migração compatível e comprovar o resultado. Uma decisão posterior aprovada deve atualizar este documento.

### 0.3 Princípios não negociáveis

1. **Útil antes de impressionante.** O usuário frequente deve chegar ao sistema desejado rapidamente.
2. **Personalidade real, sem visual genérico de IA.** Nada de enfeites, estatísticas ou depoimentos inventados.
3. **Consistência.** Cores, tipografia, botões, cards, tabelas, menus e mensagens seguem os mesmos tokens.
4. **Acessibilidade desde a primeira implementação**, não como correção final.
5. **Privacidade por padrão:** coletar o mínimo necessário, com finalidade e fundamento documentados.
6. **Sem falsas conclusões:** teste não executado, licença não verificada e dado institucional ausente são pendências.
7. **Evolução incremental:** preservar o frontend HTML/CSS/JS e backend Flask existentes, salvo ADR fundamentado.
8. **Sem deploy automático em produção:** integração aprovada significa branch e Pull Request; implantação é processo separado.

---

## 1. Visão de produto e públicos

### 1.1 O que o LSD 2.0 é

O LSD 2.0 é um **portal institucional e espaço digital de trabalho**, não somente uma landing page.

As três experiências compartilham marca, navegação e componentes:

| Ambiente | Nome | Usuário típico | Objetivo | Prioridade de interface |
|---|---|---|---|---|
| Público | **LSD Explore** | Visitante, aluno, comunidade | Conhecer o laboratório, equipe e realizações | Identidade, confiança e orientação |
| Projetos | **LSD Projects / Project Hub** | Visitante, aluno, usuário recorrente | Descobrir, avaliar e abrir aplicações e pesquisas | Busca, filtros, acesso direto e clareza |
| Autenticado | **LSD Workspace** | Membro, pesquisador, administrador | Executar tarefas, acompanhar projetos, perfil e atividades | Produtividade, permissão e baixa fricção |

A pessoa visitante deve entender o que é o LSD, quem atua nele e como explorar seus projetos. A pessoa recorrente deve chegar à aplicação habitual sem revisitar a apresentação institucional. A pessoa membro deve conseguir trabalhar em Kanban, feed, perfis e tarefas sem interferência decorativa.

### 1.2 Posicionamento visual

Referências de **princípios**, não para cópia:
- GitHub: organização, formulários e acesso rápido.
- Apple: movimento contido, narrativa visual e qualidade dos detalhes.
- Linear: produtividade, atalhos, consistência e velocidade.
- LSD: fotografias reais, cores institucionais, resultados verificáveis e mascote Lince.

### 1.3 Personalidade e linguagem

Tom padrão: **profissional, claro, humano, acolhedor sem infantilizar**. Português brasileiro como idioma principal.

**Evitar:** “revolucionário”, “o melhor do mundo”, “ecossistema disruptivo”, textos de preenchimento, superlativos sem fonte, uso excessivo de emojis, cópia de textos de produtos de IA e jargão como substituto de informação.

**Preferir:** “Conheça os projetos desenvolvidos no laboratório”, “Acessar sistema”, “Pesquisa em andamento”, “Ver equipe”, “Atualizado em...”, quando o dado for real.

A frase-conceito da hero, sujeita à aprovação editorial, é **“Ideias ganham vida aqui.”** Nunca confundir slogan com promessa mensurável.

---

## 2. Estado técnico confirmado na branch principal consultada

### 2.1 Stack e infraestrutura

Na base inspecionada do repositório LabSisData/LSD-SITE:
- Páginas em **HTML**.
- Estilos em **CSS** próprio.
- Comportamento em **JavaScript** sem necessidade demonstrada de framework de componentes.
- Backend **Python 3 / Flask**.
- Persistência **SQLite / Flask-SQLAlchemy / SQLAlchemy**.
- Estrutura de migrações com **Alembic / Flask-Migrate**, com ressalvas operacionais no guia existente.
- Autenticação com **JWT**.
- Testes Python **unittest** e verificação de sintaxe JavaScript por **Node.js**.
- Workflow CI em **.github/workflows/tests.yml**.
- Guia de implantação **DEPLOY_PYTHONANYWHERE.md**; hospedagem efetiva atual deve ser verificada antes de qualquer decisão operacional.

**Não presumir** React, Next.js, Node backend, PostgreSQL, microsserviços, Redis ou contêineres. São possibilidades futuras somente após análise e aprovação.

### 2.2 Arquivos principais identificados

| Recurso | Caminho na base inspecionada | Tratamento |
|---|---|---|
| Início | index.html | Redesenhar sem perder navegação e conteúdo verificável |
| Projetos | projetos.html | Evoluir para Project Hub sem recriar o portfólio atual |
| Cadastro | login.html | Modernizar UI, preservar validações e fluxo existente |
| Entrada | entrar-login.html | Modernizar visualmente, preservar autenticação |
| Recuperação | recuperar-senha.html | Manter fluxo seguro |
| Redefinição | redefinir-senha.html | Manter tokens/expiração e mensagens seguras |
| Workspace | dashboard.html | Reorganizar sem destruir Kanban/feed/perfil |
| Administração | admin-comunicados.html | Preservar autorização |
| API | backend/app.py | Refatoração incremental; não reescrever de uma vez |
| Compatibilidades V3 | backend/v3_features.py | Avaliar impacto antes de alterar |
| JS de acesso | src/js/auth.js | Preservar contratos; auditar armazenamento de token |
| JS de projetos | src/js/projetos.js | Reutilizar API real e validações |
| Estilo geral | src/css/styles.css | Fonte atual de paleta e base |
| Estilo projetos | src/css/projetos.css | Alinhar ao design system |
| Estilo dashboard | src/css/dashboard.css | Modernizar sem destruir estado persistido |
| Estilo autenticação | src/css/auth.css | Aplicar novos tokens |
| Documentação existente | docs/ | Ler antes de modificar estruturas consolidadas |
| Testes | tests/ | Manter e ampliar cobertura |

### 2.3 Capacidades já documentadas

- Portfólio público, busca, detalhes, status e vínculo de participantes.
- Endpoints públicos: **GET /api/projetos**, **GET /api/projetos/<id>**, **GET /api/projetos/slug/<slug>**.
- Administração de projetos e documentos com controle de permissão.
- Dashboard com Kanban, feed, membros, notificações, níveis/conquistas e recursos administrativos.
- Alternância de tema claro/escuro do dashboard, armazenada no navegador.
- Login, cadastro e recuperação de senha.
- Uploads, backup e documentação de validação do banco.

**Atenção:** nomes/status da API atual estão em português: **em_desenvolvimento**, **em_producao** e **concluido**. Não inventar um segundo conjunto incompatível de estados.

### 2.4 Restrições de evolução obrigatórias

- O backend existente possui arquivo grande e multifuncional: modularizar gradualmente, mantendo rotas, JSON e permissões.
- Há ajustes de esquema no startup e migração Alembic antiga segundo a documentação: **nunca rodar upgrade no banco de produção sem ensaio e backup validado**.
- O guia de implantação exige cuidado com caminho absoluto do SQLite em produção: não criar banco vazio acidentalmente.
- O armazenamento atual de JWT no navegador requer avaliação de risco, especialmente quanto a XSS; migrar para cookies de sessão exige plano de CSRF e compatibilidade.
- O que está na branch principal não comprova o estado do deploy real.

---

## 3. Sistema de design único e exato

### 3.1 Direção geral

Interface institucional contemporânea, **sem estética genérica de startup de IA**.

- Superfícies amplas e limpas.
- Azul-marinho predominante na hero e navegação pública; áreas de leitura em fundo claro.
- Laranja/dourado para foco de atenção e ações importantes, nunca em excesso.
- Bordas e sombras discretas.
- Fotografias e dados reais mais importantes que decoração.
- Espaçamento consistente, tipografia legível e poucos pesos/fontes.
- Ações primárias fáceis de identificar.

### 3.2 Paleta-base: tokens de referência

As cores abaixo partem da base CSS existente e constituem o **ponto de partida aprovado**, não uma garantia automática de contraste. Os tokens definitivos devem ser consolidados após medição WCAG.

| Token semântico proposto | Valor inicial | Uso |
|---|---|---|
| color-brand-navy | #061530 | Hero, navegação, assinatura de marca |
| color-brand-deep | #14284F | Textos de destaque, superfícies escuras |
| color-brand-blue | #2E5AA7 | Ações secundárias, links contrastados |
| color-brand-light-blue | #86C5FF | Detalhes em áreas escuras |
| color-brand-accent | #E8A020 | Ações pontuais, foco e detalhes de marca |
| color-success | #22C55E | Estados de êxito com apoio textual |
| color-surface | #FFFFFF | Cards e formulários |
| color-canvas | #F4F6F9 | Fundo de páginas funcionais |
| color-border | #DFE5ED | Divisores discretos |
| color-text | #1F2933 | Texto principal sobre fundo claro |
| color-text-muted | #5B6B8C | Texto secundário somente se passar em contraste |

**Norma:** nenhum novo componente deve escolher cores isoladas por preferência pessoal. Usar tokens semânticos; criar novo token somente com razão documentada.

### 3.3 Tipografia

- **Fonte atualmente existente:** Montserrat.
- **Diretriz de modernização:** avaliar **Inter** ou **Geist** para UI funcional, mas **não introduzir duas ou três famílias em paralelo sem plano**.
- Até decisão de migração aprovada: preservar Montserrat, reduzir excesso de pesos e tamanhos inconsistentes.
- Hierarquia visual sugerida:
  - Hero H1: clamp(2.6rem, 5.4vw, 4.6rem), line-height 1.05–1.15.
  - H1 de página interna: clamp(2rem, 3.5vw, 3rem).
  - H2: clamp(1.5rem, 2.4vw, 2.2rem).
  - Corpo: 1rem (16px), line-height 1.5–1.7.
  - Legendas: preferencialmente 0.875rem; evitar textos essenciais menores que 14px.
- Páginas de leitura não devem usar blocos longos de texto todo em caixa alta.
- Não suprimir zoom do navegador nem reduzir fonte de formulário mobile abaixo de 16px como padrão.

### 3.4 Grid, dimensões e espaçamento

| Regra | Padrão de referência |
|---|---|
| Largura máxima de conteúdo público | 1200px, admitindo ajustes por contexto |
| Largura máxima de leitura | ~720–780px |
| Margem mobile | 16–24px |
| Margem desktop | 24–48px |
| Espaçamento-base | Escala 4/8/12/16/24/32/48/64/96px |
| Raio de campo/botão | 8–12px |
| Raio de card | 12–18px |
| Altura de alvo interativo | Preferência 44px ou mais, sem contrariar WCAG |
| Duração de microinteração | ~120–250ms |
| Transições de seção | ~250–600ms, apenas quando agregarem valor |

Breakpoints **orientativos**, não substituem testes de conteúdo: 360/390px, 768px, 1024px, 1440px e telas maiores. Responsividade deve seguir limites do conteúdo; não assumir que todo tablet tem largura fixa.

### 3.5 Componentes obrigatórios compartilhados

- **SiteHeader:** logo, navegação, estado da sessão e atalho para projetos.
- **MobileNavigation:** menu acessível, fechamento com Escape e foco previsível.
- **Footer:** contato, links institucionais, políticas e créditos confirmados.
- **Button/Link:** primário, secundário, texto, destrutivo, desabilitado/carregando.
- **Input/FormField:** label, ajuda, erro, requisito, acessibilidade.
- **ProjectCard:** nome, tipo, descrição factual, status, ações claras.
- **StatusBadge:** cor + texto; nunca somente cor.
- **SearchInput/Filter:** semântico, responsivo, feedback.
- **Modal/Dialog:** foco contido, Escape, retorno do foco, rolagem mobile.
- **Toast/Alert:** mensagem curta, live region quando necessário.
- **EmptyState:** explica ausência de resultados e próxima ação.
- **Skeleton:** carregamento apenas quando houver espera real; sem falsa interação.
- **Breadcrumb:** em telas e páginas internas quando melhorar orientação.
- **ErrorBoundary/Fallback:** tratamento proporcional à stack, nunca tela branca.

Não duplicar componentes equivalentes em cada página. Não criar uma biblioteca de componentes complexa se HTML reutilizável e CSS em módulos resolverem.

### 3.6 Padrões de conteúdo e microcopy

- CTA deve descrever ação: **Acessar sistema**, **Conhecer projeto**, **Salvar alterações**, **Enviar solicitação**.
- Evitar “Clique aqui”, “Saiba mais” isolado quando ambíguo.
- Feedback para sucesso, falha, vazio, carregamento, permissão e desconexão.
- Dados que não existem devem aparecer como **não informado** ou ser omitidos, nunca preenchidos ficticiamente.
- Data/hora seguir pt-BR; tratar fuso adequadamente.
- Mensagem de erro não deve expor stack trace, SQL ou detalhes internos.

---

## 4. Navegação e mapa de páginas obrigatório

### 4.1 Estrutura global

Navegação pública principal sugerida:

**Logo LSD | Projetos | Laboratório | Equipe | Entrar / Minha área**

O rodapé complementa com redes sociais, contato institucional e documentos legais (aprovados). Evitar menus com links duplicados sem função.

Navegação do usuário autenticado:

**Visão geral | Projetos | Favoritos | Atividades | Kanban | Perfil | Configurações**

Exibir **Administração** apenas para papéis com acesso. A localização exata pode evoluir conforme testes de uso; nomenclaturas precisam permanecer consistentes.

### 4.2 Regra de página

Toda página deve declarar:
1. Público-alvo e objetivo.
2. Ação principal.
3. Navegação e retorno.
4. Estado sem dados.
5. Estado carregando.
6. Estado de erro.
7. Permissões e dados exibidos.
8. Metadados SEO ou orientação de não indexação.
9. Comportamento em mobile.
10. Critérios de teste e acessibilidade.

Não aceitar “página pronta” sem os dez itens definidos.

---

## 5. Blueprint exato da página inicial / LSD Explore

**Página-base existente:** index.html  
**Objetivo:** apresentar o laboratório sem impedir acesso direto às ferramentas.

### 5.1 Ordem das seções

1. **Header institucional.**
2. **Hero com Lince 3D**, título e CTA principal.
3. **Sobre o LSD** com fotografias reais e texto objetivo.
4. **Áreas de atuação** apenas se existirem informações institucionais confirmadas.
5. **Projetos e aplicações em destaque** com acesso direto.
6. **O laboratório está vivo**: atualizações reais publicadas/autorizadas.
7. **Equipe** e responsáveis com informações autorizadas.
8. **Participação/contato** por canais confirmados.
9. **Footer e links jurídicos/institucionais**.

### 5.2 Hero

Composição aprovada:
- Fundo azul-marinho com textura/linhas discretas.
- Logotipo em navegação de alto contraste.
- H1 claro: “Ideias ganham vida aqui.” (texto editorial a validar).
- Subtítulo que explica **o que é o LSD** em linguagem factual.
- CTA primário **Explorar projetos**.
- CTA secundário **Conhecer o laboratório**.
- Lince 3D central, sem tapar H1, botões ou navegação.
- Indicador discreto de rolagem, não obrigatório.

**Comportamento de entrada:** logo/textos aparecem com movimento leve; o lince inicia comportamento de repouso. O conteúdo e os botões devem ser interativos antes do fim da animação.

### 5.3 Seção Sobre Nós

- Fotografias do laboratório existentes e autorizadas, legendadas.
- Conteúdo verificável sobre pesquisa, ensino e desenvolvimento.
- Lince reaparece “espiando” pela divisória, mantendo continuidade visual.
- Em mobile, reduzir ou eliminar movimento; priorizar leitura.

### 5.4 Projetos em destaque

- Seleção de projetos reais, idealmente administrável, sem dados hardcoded inventados.
- Cards com status verdadeiro.
- Distinguir **Conhecer projeto** de **Abrir aplicação**.
- Link para Project Hub integral.
- Não mostrar contador ou porcentagem se não houver fonte de dados consistente.

### 5.5 “O laboratório está vivo”

Feed **editorial público** alimentado por registros autorizados:
- Projeto publicado.
- Atualização de versão.
- Pesquisa ou atividade divulgável.
- Evento/notícia real.

Não expor automaticamente atividades privadas, informações pessoais de membros ou logs operacionais. Se não houver conteúdo, usar estado vazio institucional elegante, não notícias fictícias.

---

## 6. Blueprint do Project Hub

**Base existente:** projetos.html e API /api/projetos.  
**Objetivo:** disponibilizar soluções para uso diário e pesquisar atividades científicas.

### 6.1 Estrutura visual

- Header persistente.
- Hero interna **compacta** com título “Explore o que criamos” e descrição.
- Campo de busca destacado.
- Filtros: **Todos / Aplicações / Pesquisas / Em desenvolvimento**, ajustados aos tipos reais.
- Para usuários autenticados: **Favoritos** e **Acessados recentemente**.
- Lista responsiva de projetos com paginação ou carregamento incremental, se necessário.
- Estado sem resultados, estado de indisponibilidade e feedback.

### 6.2 Modelo de card

1. Miniatura autorizada/otimizada ou ícone próprio.
2. Título.
3. Descrição de 1–3 linhas.
4. Tipo: aplicação/pesquisa (quando suportado).
5. Status real com texto.
6. Ação **Conhecer projeto**.
7. Ação **Acessar sistema** somente se houver URL válida e recurso disponível.
8. Controle de favorito somente quando autenticado.

Não fazer o card inteiro competir com dois botões sem hierarquia; área de clique e foco devem ser claras.

### 6.3 Detalhe de projeto

Conteúdo conforme disponibilidade:
- Nome e objetivo.
- Contexto do problema e solução.
- Pessoas/equipe com autorização.
- Tecnologias verificadas.
- Screenshots legítimos e acessíveis.
- Documentação/repositório.
- Estado e data real de atualização.
- CTA “Acessar sistema” quando aplicável.
- Voltar a resultados mantendo busca/filtros, quando possível.

O status **em_producao** no cadastro não é prova de disponibilidade em tempo real. Se houver verificação de saúde, usar cache/timeout e diferenciar “estado cadastrado” de “serviço acessível agora”.

### 6.4 Busca, favoritos e recentes

- Pesquisa por nome, descrição e, quando implementado, tecnologias/categoria.
- Filtros consistentes com o backend existente.
- Favoritos persistidos por usuário, com autorização no servidor.
- Histórico de acesso limitado, sem rastreamento invasivo; informar retenção/propósito.
- Atalho **Ctrl+K** (e Cmd+K quando pertinente) para comandos de navegação, sem capturar atalhos essenciais do navegador ou impedir tecnologia assistiva.
- Ações que exigem login devem comunicar claramente essa condição.

### 6.5 Backend: preservação de contratos

As rotas existentes em português são fonte primária. Não criar paralelamente **/api/projects** se **/api/projetos** já atende sem necessidade comprovada. Novos endpoints para favoritos/recentes são **propostas condicionais**; documentar formato, autenticação, permissões e testes antes de integrar.

---

## 7. Blueprint do Workspace e dashboard

**Base existente:** dashboard.html, CSS e scripts dedicados.  
**Objetivo:** operação diária com mínimo de distração.

### 7.1 Padrão

- Cabeçalho compacto com navegação persistente.
- Área principal de trabalho; sem hero de marketing.
- Visão geral útil, projetos favoritos e retomada.
- Recursos existentes (Kanban, feed, membros, atividades, notificações, conquistas, administração) organizados por prioridade, sem reimplementação paralela.
- Tema claro/escuro persistente e acessível.
- Dados internos separados dos conteúdos públicos.

### 7.2 Kanban

- Preservar regras reais de pontuação, atribuição, conclusão e permissão.
- Estado vazio por coluna; drag-and-drop com alternativa operável por teclado.
- Mobile: colunas com scroll horizontal/scroll-snap ou alternativa de lista, sem esmagar cards.
- Atualização de status com rollback/feedback quando API falhar.
- Não conceder pontos duplicados.

### 7.3 Feed e notificações

- Exibir autoria e data de modo consistente.
- Respeitar perfis de acesso e moderação.
- Notificações com indicador de não lidas e marcação explícita.
- Nunca apresentar atividades internas no feed público sem autorização editorial.

### 7.4 Administração

- Visibilidade e autorização no backend: esconder botão não substitui negar API.
- Confirmações para ações destrutivas.
- Logs proporcionais para ações administrativas, sem expor segredos.
- Estatísticas reais, não estimativas publicitárias.
- Backups e exportações somente para perfis autorizados.

---

## 8. Blueprint de autenticação e recuperação

**Base existente:** login.html (cadastro), entrar-login.html (entrada), recuperar-senha.html, redefinir-senha.html.

### 8.1 Layout padrão

Duas regiões no desktop:
- **Esquerda:** identidade do LSD, texto curto e, quando houver desempenho, mascote integrado.
- **Direita:** formulário de leitura rápida inspirado em clareza de produto, não uma cópia do GitHub.

No mobile: **formulário primeiro**; painel decorativo reduzido/omitido. Sempre mostrar “Voltar ao site” e ligação entre entrar/cadastrar.

### 8.2 Comportamento do lince no login

- Olhar acompanha campo focado com suavidade.
- Ao digitar senha, desvia o olhar de forma meramente decorativa; **não é controle de segurança**.
- Nenhuma tecla digitada, valor de campo ou dado pessoal deve ser encaminhado ao motor 3D, Analytics ou serviço externo.
- O formulário funciona idêntico sem animação/WebGL.

### 8.3 Formulários

- Labels explícitos e mensagens de erro ao lado do campo.
- Validação no cliente **e** no servidor.
- Botão “Entrar/Criar conta” possui feedback e bloqueio contra envios duplicados.
- Campos de senha com controle acessível de visibilidade.
- Autocomplete apropriado.
- Não revelar existência de e-mail nos fluxos de recuperação.
- Erros de autenticação não exibem detalhes técnicos.
- Campos coletados em cadastro devem ter finalidade documentada e passar por minimização de dados.

### 8.4 Recuperação de senha existente

A documentação do projeto descreve tokens temporários, resposta genérica, limite de solicitações e expiração. **Preservar e retestar essas propriedades** no domínio real com SMTP autorizado. Não enviar senhas, tokens ou links de redefinição para logs públicos/Analytics. HTTP sem TLS para login é inaceitável no deploy final.

---

## 9. Página 404 e páginas auxiliares

### 9.1 Página 404 obrigatória

- Mesmo logo, navegação e footer das demais páginas.
- Título: “Página não encontrada”.
- Explicação objetiva sem culpar o usuário.
- Botões “Voltar ao início” e “Explorar projetos”.
- Arte discreta do lince opcional e leve, nunca necessária.
- Resposta HTTP **404 real**, não HTML de erro servido com 200.
- Sem vazamento de caminhos internos ou stack trace.

### 9.2 Estados de erro

Padronizar 400, 401, 403, 404, 409, 429 e 500 no contexto de API ou páginas. Distinguir “é necessário entrar” de “você não tem permissão”, evitando expor dados privados.

### 9.3 Documentos institucionais

Criar acesso claro a Política de Privacidade, Termos de Uso e preferências de cookies **quando aplicável e após validação institucional**. Não criar texto legal fictício que pareça aprovado.

---

## 10. Especificação do Lince 3D

### 10.1 Identidade

Mascote original do LSD: lince amigável e expressivo, **não infantilizado, não cópia do Octocat**, com olhos vivos, orelhas características e cores discretamente relacionadas ao laboratório.

### 10.2 Cenários definidos

| Contexto | Presença | Ação |
|---|---|---|
| Hero pública | Destaque | Pisca e acompanha cursor com olhos/cabeça |
| Sobre Nós | Divisória | Aparece espiando, acompanhando rolagem sem bloquear leitura |
| Login | Opcional | Olhar acompanha foco e desvia ao digitar senha |
| Project Hub | Muito discreto | Estado vazio/ilustração pontual, sem roubar espaço |
| Workspace | Ausente por padrão | Prioridade total à produtividade |
| Mobile / baixo desempenho | Alternativa estática | Nenhum bloqueio, leve e acessível |

### 10.3 Regras de animação

- Movimento de olhos e cabeça com interpolação suave e ângulo limitado.
- Piscar e repouso discretos; evitar reações repetitivas.
- Pausar/renderizar sob demanda quando fora da viewport ou com aba oculta.
- Respeitar **prefers-reduced-motion**.
- Considerar perda de contexto WebGL e reinicialização segura.
- Remover event listeners, timers, texturas, geometrias e recursos ao desmontar.
- Não acionar ações externas ou coletar cursor como perfil comportamental.
- Nenhuma animação pode interceptar clique em CTA.

### 10.4 Stack do 3D

Three.js é opção para a base JS atual; React Three Fiber somente se React for legitimamente integrado. GSAP é opcional, não obrigatório. Modelo GLB/GLTF deve ter autoria/licença confirmada. Se inexistente, **componente preparado + fallback claramente identificado**, sem fingir que está pronto.

### 10.5 Orçamento de desempenho

Estabelecer orçamento após medir o baseline. Como meta inicial de projeto, manter o recurso 3D pequeno, carregar sob demanda e limitar custo de GPU/CPU. Não prometer 60 FPS universal, inclusive em dispositivos móveis. Não baixar recursos de terceiros sem licença verificada.

---

## 11. Padrão de acessibilidade — WCAG 2.2 AA como alvo

A acessibilidade é requisito de TODAS as páginas, não apenas do formulário.

### 11.1 Critérios de UI

- Contraste texto comum **≥ 4,5:1** (ressalvadas exceções WCAG).
- Texto grande **≥ 3:1** (ressalvadas exceções).
- Componentes e indicadores não textuais com contraste aplicável **≥ 3:1**.
- Foco visível, ordem de tabulação lógica, sem armadilhas de teclado.
- Labels, grupos de radio/checkbox, instruções e mensagens de erro associados corretamente.
- Não depender apenas da cor para informar status.
- Textos alternativos descritivos para imagem informativa, alt vazio para decorativa.
- Ícones/botões com nomes acessíveis; sem elementos clicáveis construídos de div sem semântica.
- Alvos de toque adequados, sem impedir zoom.
- Reflow e modo retrato sem rolagem horizontal indevida.
- Pausa/redução de movimento; animação não deve ser requisito de uso.
- Modais com foco e Escape; notificações com anúncios adequados para leitor de tela.
- Testes com teclado **e** leitor de tela em ao menos fluxos críticos.

### 11.2 Matriz mínima por página

- Inicial: navegar para projetos sem mouse; acessar conteúdo sem assistir animações.
- Projetos: filtrar e entrar em detalhe usando teclado; card com nome/função claros.
- Login: todos os campos acessíveis, erros vinculados, botão com estado.
- Dashboard: operar ações essenciais, inclusive Kanban, sem dependência exclusiva de arrastar.
- Admin: ações destrutivas acessíveis e confirmáveis.
- 404/legal: títulos e navegação previsíveis.

Não declarar conformidade integral somente com Lighthouse/axe; incluir revisão manual.

---

## 12. SEO técnico, indexação e compartilhamento

### 12.1 Metadados por página pública

Cada documento público indexável deve possuir:
- **title** exclusivo e factual.
- **meta description** própria, sem duplicação automática.
- H1 coerente e único na estrutura principal.
- URL canônica absoluta, coerente com redirects/sitemap.
- Open Graph: title, description, URL, type, imagem de compartilhamento.
- Twitter/X card quando pertinente.
- Idioma pt-BR e hierarquia semântica.
- Favicons/identidade própria e **imagem OG institucional autorizada**, referência 1200x630px.

**Páginas privadas, login, perfil interno, dashboard, administração e recuperação:** avaliar **noindex** por meta robots ou X-Robots-Tag quando pertinente. **Noindex não é mecanismo de segurança**, e páginas privadas exigem autenticação/controle de acesso.

### 12.2 Exemplo de cabeçalho da página de projetos

~~~html
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Projetos | Laboratório de Sistemas e Dados — IFCE</title>
  <meta name="description" content="Conheça as aplicações e pesquisas desenvolvidas pelo Laboratório de Sistemas e Dados do IFCE Campus Maranguape.">
  <link rel="canonical" href="https://lsd.maranguape.ifce.edu.br/projetos.html">
  <meta property="og:type" content="website">
  <meta property="og:title" content="Projetos — LSD">
  <meta property="og:description" content="Aplicações e pesquisas do Laboratório de Sistemas e Dados.">
  <meta property="og:url" content="https://lsd.maranguape.ifce.edu.br/projetos.html">
  <meta property="og:image" content="https://lsd.maranguape.ifce.edu.br/src/images/og-lsd.jpg">
  <meta name="twitter:card" content="summary_large_image">
</head>
~~~

**Atenção:** a imagem do exemplo é uma **convenção de nome a implementar**, não arquivo comprovadamente existente; somente publicar a tag quando o recurso real tiver sido criado e validado. A URL canônica deve refletir o roteamento final e os redirects efetivos.

### 12.3 sitemap.xml

- Servir em **/sitemap.xml** com HTTP 200 e conteúdo XML válido.
- Incluir apenas páginas públicas indexáveis e canônicas.
- Incluir páginas públicas de projetos se tiverem URLs distintas indexáveis.
- **Não incluir** login, administração, endpoints API, recuperação, dados privados, query strings de sessão ou URLs temporárias.
- Usar data lastmod apenas quando lastmod refletir alteração real.
- Validar com parser XML e inspeção HTTP.

### 12.4 robots.txt

- Servir em **/robots.txt**, texto simples.
- Referenciar sitemap.
- Declarar regras compatíveis com o site.
- Nunca usar robots.txt para proteger informações privadas.
- Não bloquear assets essenciais sem justificativa.
- Para páginas que exigem noindex, permitir acesso ao robô quando necessário para processar diretiva, enquanto o **controle de acesso real** continua no servidor.

### 12.5 URLs canônicas e redirects

- Escolher padrão final da origem **https://lsd.maranguape.ifce.edu.br/**.
- Redirecionar HTTP para HTTPS, ao implantar.
- Evitar múltiplas variantes da mesma página.
- Usar redirecionamentos 301/308 para alterações permanentes, com testes.
- Não apontar canonical de todas as páginas para homepage.
- Retornar 404 real para inexistentes.

### 12.6 Dados estruturados schema.org

- Preferir **JSON-LD** e tipos que descrevam fatos efetivamente confirmados, como Organization, EducationalOrganization, WebSite, BreadcrumbList e CreativeWork/SoftwareApplication quando elegíveis.
- Não inventar endereço, CNPJ, qualificações, avaliações ou prêmios.
- Validar sintaxe, campos exigidos e coerência com conteúdo visível.
- Structured data **não garante rich result**.

### 12.7 Search Console

- Verificar propriedade de domínio/URL com conta institucional autorizada.
- Enviar sitemap, verificar cobertura, inspeção de URL e problemas reais.
- Não inserir tokens/arquivos de verificação não autorizados.
- Documentar propriedade responsável e acesso administrativo.
- Publicar sitemap **não garante indexação**.

---

## 13. Google Analytics, eventos e rastreamento

### 13.1 Antes de adicionar qualquer script

1. Identificar finalidade institucional legítima e responsável pelo tratamento.
2. Verificar se Google Analytics/Tag Manager já estão instalados.
3. Definir política de privacidade e categoria de coleta.
4. Configurar preferência/consentimento conforme base legal e orientações institucionais aplicáveis.
5. Minimizar coleta e evitar duplicar page_view.

**Não ativar Analytics apenas porque existe neste roteiro.** A implantação depende da decisão institucional e do tratamento de dados apropriado.

### 13.2 Plano de eventos proposto (sem dados pessoais)

| Evento sugerido | Gatilho | Parâmetros permitidos |
|---|---|---|
| project_search | Busca efetivamente utilizada | categoria, não o texto bruto se puder conter dados pessoais |
| project_view | Detalhe aberto | ID público do projeto |
| project_open_app | Clique em aplicação externa | ID público, tipo |
| favorite_toggle | Ação em favorito | tipo da ação; sem ID privado de usuário |
| navigation_cta | Clique em CTA institucional | nome técnico do botão |
| form_error_category | Validação de categoria não sensível | categoria genérica, jamais valor do campo |

Evitar transmissão de nome, e-mail, senha, token, dados de perfil, termos de busca pessoais, identificador privado de usuário ou URL com query sensível.

### 13.3 Banner e controle de cookies

Se houver cookies/scripts não necessários que exijam consentimento:
- Escolhas claras de aceitar/rejeitar/configurar.
- Sem consentimento pré-selecionado.
- Bloqueio efetivo dos scripts dependentes de consentimento.
- Revogação/alteração posterior.
- Registro proporcional de escolha, sem excesso de dados.
- Testar antes de consentir, depois de rejeitar e após revogar.

Cookies estritamente necessários exigem transparência, mas não automaticamente o mesmo mecanismo de consentimento que tecnologias opcionais.

### 13.4 Integrações externas

Inventariar cada CDN, fonte, mapa, API, analytics, serviço de e-mail, modelo 3D e script:
- Provedor, finalidade, dados enviados, licença/contrato quando pertinente.
- Permissões, segredo, manutenção, fallback e impacto de indisponibilidade.
- Transferência internacional e riscos de privacidade quando aplicável.
- Restringir scripts de terceiros conforme política de segurança.
- Não registrar informação privada em analytics.

---

## 14. Segurança obrigatória

### 14.1 Transporte e infraestrutura

- HTTPS válido e redirecionamento da origem HTTP, testados no domínio real.
- Certificados geridos corretamente; segredos fora do repositório.
- HSTS somente após confirmar HTTPS confiável e cobertura da origem; avaliar subdomínios antes de incluir includeSubDomains/preload.
- Não expor arquivos .env, SQLite, logs, backups, diretórios internos ou arquivos temporários por rotas públicas.
- Backup criptografado/isolado conforme política, com restauração ensaiada e retenção definida.

### 14.2 Cabeçalhos HTTP

Configurar e **testar no proxy/servidor efetivo**:
- Content-Security-Policy — começar com avaliação/Report-Only quando necessário, evitando bloquear funcionalidades legítimas sem teste.
- X-Content-Type-Options: nosniff.
- Referrer-Policy adequada (por exemplo strict-origin-when-cross-origin, após análise).
- Permissions-Policy proporcional ao uso do site.
- Proteção contra framing, preferencialmente frame-ancestors via CSP; manter coerência com X-Frame-Options caso usado.
- Strict-Transport-Security após condições descritas.
- Políticas de cache para respostas com dados privados.

A presença do header isoladamente não comprova segurança. Não copiar configuração genérica sem observar fontes/CDNs/WebGL atuais.

### 14.3 Autenticação e autorização

- Autorização validada em **cada endpoint sensível**, jamais só via interface.
- Senha com hash adequado; nunca senha ou token em logs.
- JWT com validação estrita de algoritmo, expiração e revogação quando aplicável.
- Avaliar armazenamento atual em localStorage/sessionStorage; mitigar XSS e planejar migração segura se aprovada.
- Se usar cookies de autenticação, configurar Secure/HttpOnly/SameSite e proteção CSRF compatível.
- Rate limiting especialmente em login, cadastro, recuperação e endpoints caros.
- CORS restrito às origens necessárias, com credenciais somente quando justificadas.
- Mensagens sem enumeração de contas; logout consistente.
- Segredos exigidos por ambiente, com rotação e nunca valores padrão em produção.

### 14.4 Validação e upload

- Validação de entrada, comprimento, tipo, URL e permissões no backend.
- Proteção contra XSS, SQL injection, manipulação de path, upload perigoso e SSRF onde houver busca de URL remota.
- Arquivos com MIME/extensão/tamanho verificados; nomes saneados, armazenamento seguro e permissões de download.
- Não retornar e-mails privados na API pública de projetos ou membros.
- Paginação e limites para endpoints listáveis.
- Proteção contra mudanças de estado indevidas e reenvios acidentais.

### 14.5 Banco e migração

- **Nunca** executar migration destrutiva diretamente em produção.
- Backup verificável antes de alteração de schema.
- Simular migration em cópia anonimizada/protegida.
- Plano de rollback, checagem de integridade e comparação de contagens.
- Preservar dados e uploads existentes; instalação limpa deve funcionar sem dados legados, quando homologada.
- Não expor banco em pastas servidas estaticamente.

### 14.6 Auditoria e incidentes

- Logs sanitizados e retenção definida.
- Registrar ações administrativas relevantes sem segredos.
- Monitorar indisponibilidade, erros 5xx e falhas recorrentes.
- Procedimento institucional de incidente de segurança e solicitação de titular.
- Nenhum agente pode publicar ou alterar infraestrutura sensível sem permissão aplicável.

---

## 15. LGPD, conteúdo institucional e direitos autorais

### 15.1 Inventário mínimo de dados

Para cada formulário e funcionalidade identificar:
- Dado pessoal coletado.
- Finalidade.
- Base legal validada pelo responsável.
- Onde é armazenado.
- Com quem é compartilhado.
- Prazo/critério de retenção.
- Quem tem acesso.
- Como corrigir, obter ou excluir quando cabível.

Consentimento **não** é automaticamente a base legal de todo tratamento; para setor público e pesquisa acadêmica a análise deve considerar o enquadramento real e orientações da ANPD.

### 15.2 Política de Privacidade

Deverá corresponder ao sistema real e, conforme aplicável, identificar:
- Controlador responsável; não presumir que o laboratório tem personalidade jurídica autônoma.
- Contato institucional e canal para titulares.
- Dados e finalidades.
- Bases legais e compartilhamento.
- Cookies/analytics/terceiros.
- Retenção e direitos.
- Eventual transferência internacional.
- Data e revisão.

**Exige validação institucional/jurídica.** Nenhum agente pode inventar CNPJ, controlador, encarregado ou texto como se estivesse aprovado.

### 15.3 Termos de Uso

Documentar condições de uso das contas, regras de conteúdo, projetos, moderação, responsabilidades e canais de contato conforme atividades reais. Aprovação institucional necessária.

### 15.4 Direitos do titular e exclusão

- Canal de solicitação visível e acessível.
- Procedimento seguro para identidade e proteção contra solicitação de terceiro.
- Acesso, correção, informações de compartilhamento, oposição/revogação e eliminação/anonimização quando cabíveis.
- Manter dados exigidos por obrigação legal quando aplicável; exclusão não significa apagar indiscriminadamente backups, registros legais e evidências.
- Registrar conclusão do pedido sem expor detalhes pessoais.

### 15.5 Imagens, modelos e fontes

Todo recurso precisa de origem/licença/autorização:
- Fotos do laboratório e pessoas identificáveis.
- Imagens de equipe e depoimentos.
- Ícones, tipografias, ilustrações.
- Lince 3D, texturas e animações.
- Prints, imagens de projetos, logotipos de terceiros.
- Créditos exigidos pela licença.

Não usar imagem encontrada na web como livre sem verificação. Quando a licença não puder ser confirmada: **pendência institucional/autorais**.

### 15.6 Depoimentos, números e promessas

- Só publicar depoimentos verificáveis com autorização apropriada.
- Contadores reais vindos do sistema, nunca números de vitrine.
- Não publicar afirmações de “100% seguro”, “melhor”, “garantido” sem evidências.
- Se não houver notícia, projeto ou fotografia autorizada, não inventar conteúdo para preencher layout.

### 15.7 Política de reembolso

**Condicional:** somente se o LSD oferecer transação comercial sujeita a regras de consumo. Se o site não vender nada, registrar “não aplicável”; não criar política fictícia de reembolso.

---

## 16. Desempenho, imagens e experiência responsiva

### 16.1 Indicadores

Metas de qualidade de experiência, avaliadas preferencialmente no **percentil 75** de dados reais:
- LCP ≤ 2,5 segundos.
- INP ≤ 200 ms.
- CLS ≤ 0,1.

Não declarar metas como atingidas sem evidência. Medir mobile e desktop, condição real de rede e dispositivos modestos.

### 16.2 Imagens

- Converter/servir variantes adequadas, por exemplo WebP/AVIF quando suportado, com fallback quando necessário.
- srcset/sizes para fotografias.
- Definir dimensões ou aspect-ratio para evitar CLS.
- Lazy loading abaixo da dobra; **não** aplicar lazy ao recurso LCP sem avaliação.
- Compressão sem perda visual excessiva e metadados privados removidos das fotos públicas.
- Alt acessível e específico; fotos decorativas com alt vazio.
- Não entregar a imagem original de muitos megabytes em card pequeno.
- Usar mesma imagem OG válida em links institucionais ou variantes próprias por página.

### 16.3 Scripts/estilos

- Carregar somente o necessário por página.
- Evitar múltiplas bibliotecas de animação com funções redundantes.
- Reduzir código bloqueante e listeners globais.
- Defer/module quando adequado à stack.
- Testar layout com fontes carregando e com fallback.
- Remover animação/3D quando impedir interação ou degradar significativamente o desempenho.

### 16.4 Mobile

- Menu operável com polegar e teclado.
- Cards empilhados/grade adaptativa.
- Formulário sempre legível sem zoom forçado.
- Modais com rolagem interna e botão salvar alcançável.
- Kanban com alternativa de navegação.
- Safe areas quando houver notch.
- Testar Firefox, Chrome, Safari móvel quando disponível e tamanhos mínimos úteis.

---

## 17. Arquitetura alvo de evolução — sem reescrita imediata

### 17.1 Organização

Preservar os arquivos atuais e introduzir novos módulos por responsabilidade, **sem reorganização destrutiva do repositório durante o desenvolvimento paralelo**.

Divisão conceitual:
- **Apresentação:** HTML, CSS, recursos visuais, componentes e scripts de interface.
- **Aplicação:** endpoints Flask, autenticação, validações, serviços.
- **Domínio:** regras de projetos, membros, favoritos, histórico, atividades.
- **Persistência:** SQLAlchemy/SQLite, migrations, uploads.
- **Operação:** ambiente, WSGI, backup, monitoramento, CI.

Essa divisão é lógica; não exige muitas camadas/classes artificiais.

### 17.2 Contratos e fontes de verdade

- O banco é a fonte de registros dos projetos; não manter arrays públicos fictícios duplicados.
- A API existente /api/projetos é a fonte inicial do catálogo.
- Toda nova API deve ter formato de erro e permissão consistente.
- Favoritos e acessos recentes são recursos **a implementar**, não presumir que já existem.
- Apenas informações autorizadas podem alimentar a seção pública de atualizações.
- Mudança de API exige testes, migração e documentação no mesmo PR.

### 17.3 Arquitetura do frontend

- Criar/usar tokens de design compartilhados.
- Evitar regras globais do tipo nav, button ou h1 que afetem toda página sem controle.
- Preferir classes/escopos semânticos e estados de componente.
- Não adicionar framework completo apenas para realizar o lince.
- Um comportamento funcional deve existir em um módulo principal, não em múltiplos scripts concorrentes.

### 17.4 Dívida técnica conhecida a validar

- backend/app.py possui elevado número de linhas e múltiplas responsabilidades.
- CSS possui tokens parcialmente repetidos por página.
- Documentação de migration pede cautela por revisão antiga.
- Token JWT é armazenado no navegador na base consultada.
- Não foi verificada, nesta inspeção, cobertura integral de SEO, LGPD, CSP e implantação atual.

Esses itens são **pontos para avaliação**, não declarações automáticas de vulnerabilidade explorável.

---

## 18. Três agentes: funcionamento, autonomia e propriedade

### 18.1 Papéis

| Agente | Ferramenta principal | Escopo de produção | Não deve fazer |
|---|---|---|---|
| 1 — UI/UX | FCC | Hero, design system, Lince 3D, páginas e componentes visuais, textos aprovados, alt, UX | Alterar backend/banco/autenticação |
| 2 — Full Stack | Codex | API, serviços, modelos, persistência, integrações, SEO servidor, segurança, testes de backend | Editar CSS/hero/layouts sob propriedade do 1 |
| 3 — Auditor/Publicador | Instância isolada | Auditoria técnica, acessibilidade, SEO, privacidade, integração, relatório e PR | Implementar funcionalidades, “consertar” código dos outros |

### 18.2 Condição atual de trabalho

Os agentes estão em **terminais diferentes no mesmo diretório**, sem comunicação direta. Isso **não** significa isolamento automático. Regras:

1. Antes de editar, inspecionar **git status** e identificar arquivos sob propriedade do agente.
2. Nunca alterar ao mesmo tempo o mesmo arquivo.
3. Não sobrescrever alterações preexistentes nem usar reset/clean destrutivo.
4. Em arquivos mistos, implementar em módulo isolado; documentar ponto de integração pendente.
5. Configurações compartilhadas, lockfiles e operações de instalação ficam reservadas a uma janela coordenada de integração.
6. Cada agente grava apenas seu relatório.
7. O Agente 3 só audita o **snapshot estável** após encerramento da etapa dos desenvolvedores.
8. Durante auditoria e push, congelar novas edições e conferir novamente o estado do Git.
9. Nunca publicar alterações não revisadas.
10. Para reduzir conflitos no futuro, considerar Git worktrees como evolução opcional.

### 18.3 Memória operacional e “continue”

O contexto persistente é a documentação em arquivos do próprio projeto, e não “memória mágica” entre terminais:

- docs/agents/AGENTE-1-STATUS.md
- docs/agents/AGENTE-2-STATUS.md
- docs/agents/AGENTE-2-CONTRATOS.md (se necessário)
- docs/agents/AGENTE-3-AUDITORIA.md
- docs/agents/AGENTE-3-PUBLICACAO.md
- docs/agents/PLAN.md e TASKS.md quando houver responsável de escrita definido.

Cada status deve registrar tarefa, estado, arquivos, testes, bloqueios e próximo passo.

Ao receber **continue**, o agente:
1. Relê suas instruções fixas e o documento-mestre.
2. Confere o repositório e seu relatório.
3. Seleciona a próxima tarefa segura ainda pendente.
4. Implementa somente sua parte; testa e registra evidências.
5. Não declara fase concluída antes da validação.
6. Para em caso de bloqueio que exija credencial, autorização, decisão institucional ou arquivo do outro agente.

O comando **continue** não cria execução em background nem garante persistência entre novas sessões sem recarregar instruções.

---

## 19. Auditoria do Agente 3 e responsabilidade pela publicação

### 19.1 Escopo consolidado

A auditoria deve abranger, com status individual:
1. Vícios de IA (somente problemas demonstráveis).
2. Code smells, duplicação, complexidade e arquitetura.
3. Regressões funcionais, integração e testes.
4. Formulários e proteção de dados/LGPD.
5. Política de Privacidade e Termos de Uso.
6. Contraste, WCAG 2.2 AA e navegação por teclado.
7. Textos alternativos, botões claros e mensagens.
8. Direitos de imagens, Lince 3D e licenças.
9. Depoimentos reais, promessas e dados institucionais.
10. Coleta mínima e direitos de exclusão/acesso.
11. Analytics, consentimento, cookies e scripts de rastreamento.
12. Integrações de terceiros.
13. Política de reembolso, se aplicável.
14. Sitemap, robots, title/description, canonical, OG, schema.org, Search Console.
15. HTTPS, redirects, cabeçalhos, CORS, autenticação, upload, backups.
16. Desempenho, mobile e acessibilidade real.

### 19.2 Severidade

| Grau | Exemplo | Bloqueia publicação? |
|---|---|---|
| P0 | Exposição grave de dados, falha crítica de autorização, perda iminente | Sim |
| P1 | Quebra importante, risco relevante de segurança/privacidade, inacessibilidade de função essencial | Sim |
| P2 | Débito técnico real, requisito importante incompleto | Corrigir ou aceitar exceção documentada e autorizada |
| P3 | Ajuste incremental não bloqueante | Não, com registro |

Problemas legais/institucionais não comprovados devem ser classificados como **pendente de validação** e podem bloquear o material correspondente. O agente não pode dar parecer jurídico definitivo.

### 19.3 Modelo de pendência

~~~text
ID: AUD-0001
Categoria: Acessibilidade / LGPD / SEO / Código / Arquitetura / Segurança
Severidade: P0 / P1 / P2 / P3
Responsável: Agente 1 / Agente 2 / Responsável institucional
Arquivo/página: caminho e linhas
Evidência: log, teste, captura ou trecho
Impacto: consequência concreta
Correção: ação verificável
Critério de aceite: teste/inspeção a repetir
Status: aberto / corrigido / não verificável / aceito com justificativa
~~~

### 19.4 Publicação

Se os gates estiverem aprovados:
- Validar remote **LabSisData/LSD-SITE**, branch base e ausência de mudanças concorrentes.
- Revisar cada arquivo staged; não usar inclusão indiscriminada.
- Fazer commit descritivo apenas do conjunto aprovado.
- Push para branch de desenvolvimento.
- Abrir Pull Request para main, com resumo, testes, auditoria, riscos, migrations, rollback e pendências não bloqueantes.
- Registrar URL, hash e evidência do push.
- **Não efetuar merge automático nem deploy em produção.**

Se reprovado: não publicar; registrar correções por Agente 1, Agente 2 e responsáveis institucionais, inclusive ordem quando dependerem entre si. Reauditar após correção.

---

## 20. Plano de implementação de ponta a ponta

### Fase 0 — Reconhecimento e baseline
**Saída:** inventário de arquivos, rotas, banco, CSS, testes, riscos e responsáveis.  
**Gate:** não há risco de sobrescrever trabalho ativo; backup/migrations identificados.

### Fase 1 — Design system e fundação
**Agente 1:** tokens, tipografia, header/footer, botões, campos, cards, componentes.  
**Agente 2:** contratos existentes e serviços de projetos, validações.  
**Gate:** componentes responsivos e rotas preservadas.

### Fase 2 — Explore
**Agente 1:** hero, fotos, Sobre, equipe, seções, narrativa.  
**Agente 2:** conteúdo de projetos/atividades público e autorizado.  
**Gate:** navegação e CTA utilizáveis sem 3D.

### Fase 3 — Project Hub
**Agente 1:** busca/filtro/cards/detalhe/estados.  
**Agente 2:** APIs e lógica real de busca, favoritos, recentes, status e permissões.  
**Gate:** dados reais, sem falsos status, fluxo de acesso testado.

### Fase 4 — Lince 3D
**Agente 1:** modelo autorizado, comportamento, fallback e sincronização.  
**Agente 2:** apoio de integração/desempenho quando necessário.  
**Gate:** não bloqueia UI, respeita reduced-motion e não degrada significativamente a página.

### Fase 5 — Workspace e autenticação
**Agente 1:** interface de login, dashboard e componentes de produtividade.  
**Agente 2:** funcionalidade, permissões, persistência e regressões.  
**Gate:** nenhum fluxo antigo quebrado; mobile/teclado funcional.

### Fase 6 — SEO, conteúdo e privacidade
**Agente 1:** headings, metadados no HTML, OG visual, alt e páginas legais visuais.  
**Agente 2:** sitemap, robots, canonical servidor, indexação técnica, Analytics condicionado, cookies, dados e headers.  
**Gate:** rastreamento autorizado, páginas privadas protegidas, informações institucionais validadas.

### Fase 7 — Homologação e auditoria
**Agente 3:** testes, WCAG, LGPD, arquitetura, segurança, SEO, desempenho e qualidade.  
**Gate:** P0/P1 zerados, P2 justificados/corrigidos, evidências arquivadas.

### Fase 8 — PR e publicação controlada
**Agente 3:** staging, commit, push para branch, Pull Request.  
**Gate:** revisão humana e requisitos operacionais antes de merge/deploy.

---

## 21. Plano de testes e critérios de aceite

### 21.1 Testes automatizados existentes

Na raiz do código, em ambiente seguro:

~~~bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -q
for file in src/js/*.js; do node --check "$file"; done
~~~

**Não executar instalação concorrente em diretório compartilhado** quando agentes ativos puderem interferir. Preferir ambientes virtuais isolados. Confirmar pipeline do PR no GitHub.

### 21.2 Testes de ponta a ponta essenciais

| Fluxo | Verificação |
|---|---|
| Visitante → projeto | Hero → buscar → abrir detalhe → acessar aplicação |
| Cadastro | Dados válidos/inválidos, indicação de erro, permissões |
| Login/logout | Sessão, expiração, tentativa inválida, redirecionamento |
| Recuperação | Resposta genérica, token, expiração, proteção de conta |
| Favoritos | Adicionar/remover, persistência e isolamento entre usuários |
| Recentes | Limite, finalidade e não exposição de terceiros |
| Kanban | Criar, assumir, mover, concluir, pontuação sem duplicação |
| Feed | Postar, comentar, permissões e feedback |
| Admin | Controle servidor, não apenas UI |
| Upload | Tipo/tamanho/acesso e arquivo malicioso |
| Privacidade | Cookies rejeitados, coleta bloqueada, dados omitidos |
| Acessibilidade | Teclado, foco, zoom, leitor de tela |
| SEO | Sitemap/robots/canonical/OG/status 404/noindex |
| Segurança | Headers, redirects HTTPS, CORS, sessão e cache |
| Lince | Mouse, fallback, reduced-motion, baixa potência |

### 21.3 Matriz mínima de dispositivos

- Mobile 360px, 390px.
- Tablet ~768px.
- Notebook 1024px e 1366px.
- Desktop largo 1440px+.
- Testar navegador Firefox e Chromium; Safari móvel se disponível.
- Testar throttling de rede/CPU e equipamentos modestos.
- Capturas visuais não substituem teste interativo.

### 21.4 Critério de página pronta

Uma página **não** está pronta somente por “parecer bonita”. Deve:
- Ter objetivo e CTA claros.
- Apresentar dados reais e tratamento de estados.
- Funcionar em desktop e mobile.
- Ser acessível por teclado e com foco visível.
- Passar contraste e revisão semântica.
- Não expor dados indevidos.
- Possuir metadados corretos/noindex apropriado.
- Não gerar erros de console/rede relevantes.
- Respeitar contrato API e permissão.
- Ter testes correspondentes executados e registrados.
- Passar auditoria sem problemas bloqueantes.

---

## 22. Checklist por página — modelo replicável

Para qualquer nova página, abrir uma tarefa com:

~~~text
Nome/URL:
Ambiente: Explore / Projects / Workspace / Institucional
Público:
Objetivo:
Ação primária:
Dados necessários e origem:
Permissões:
Componentes compartilhados:
Layout desktop:
Layout mobile:
Estados loading/vazio/erro:
SEO: title, description, canonical, OG, robots, schema
Acessibilidade: teclado, foco, rótulos, alt, contraste, movimento
Privacidade/LGPD: dados, finalidade, base legal, terceiros, retenção
Segurança: validação, sessão, autorização, headers, cache
Performance: peso de imagens/scripts, CLS, LCP, INP
Testes planejados:
Critério de aceite:
Responsável:
Status/evidência:
~~~

### 22.1 Regra para novas páginas

Nenhum agente deve criar uma página com cabeçalho e rodapé divergentes, tokens diferentes, login improvisado ou conexão direta ao banco fora das camadas existentes. Se nova seção exigir padrão visual distinto, deve ser **variante documentada**, não exceção silenciosa.

---

## 23. O que ainda exige confirmação e não pode ser inventado

1. Local e tecnologia exata da hospedagem de produção atual.
2. Estado atual dos commits locais dos três agentes.
3. Licença/autoria do modelo 3D do Lince e demais recursos visuais.
4. Controlador e encarregado de dados aplicáveis ao LSD/IFCE e textos oficiais.
5. Uso autorizado de Analytics/Tag Manager e base legal para rastreamento.
6. Existência de políticas aprovadas e canais institucionais.
7. Validação das fotografias pessoais e depoimentos.
8. Resultados reais de Core Web Vitals, WCAG e varredura de segurança.
9. Cobertura real do sitemap/robots/canonical/schema e indexação do domínio.
10. Necessidade de política de reembolso (provavelmente não aplicável a um portal sem vendas; confirmar).
11. Contratos novos do Project Hub (favoritos, recentes, tipos, busca global).
12. Ambiente de staging e processo de homologação para merge/deploy.

**Não preencher essas lacunas por suposição**. É permitido preparar a interface/estrutura e registrar pendência sem marcar como concluído.

---

## 24. Referências oficiais e documentos de base

### Repositório do sistema

- Código-fonte: https://github.com/LabSisData/LSD-SITE
- Documentação existente: https://github.com/LabSisData/LSD-SITE/tree/main/docs
- Guia de implantação: https://github.com/LabSisData/LSD-SITE/blob/main/DEPLOY_PYTHONANYWHERE.md
- Workflow de testes: https://github.com/LabSisData/LSD-SITE/blob/main/.github/workflows/tests.yml

### Engenharia e padrões

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Contraste mínimo: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum
- Google Search — Sitemap: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- Google Search — Canonical: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- Google Search — Dados estruturados: https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data
- Google Search — Robots: https://developers.google.com/search/docs/crawling-indexing/robots/intro
- Core Web Vitals: https://web.dev/articles/vitals
- OWASP Secure Headers: https://owasp.org/www-project-secure-headers/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- ANPD — materiais orientativos: https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes
- LGPD (Lei 13.709/2018): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- Lei de Direitos Autorais (Lei 9.610/1998): https://www.planalto.gov.br/ccivil_03/leis/l9610.htm

---

## 25. Declaração de implementação e governança

**Este é o padrão técnico e visual de referência para toda a plataforma LSD 2.0.**

Ele **não** afirma que o LSD 2.0 já está integralmente implementado. Cada requisito precisa ter evidência de execução, teste e aprovação. O design não é autorização para publicar dados pessoais; SEO não substitui segurança; uma auditoria automática não equivale a conformidade legal; um push ao GitHub não significa implantação.

Qualquer pessoa ou agente que receber este documento deve conseguir:
1. Entender a missão do LSD.
2. Identificar o visual e o comportamento esperado de todas as páginas.
3. Preservar a arquitetura real e os dados existentes.
4. Desenvolver a próxima funcionalidade sem reinventar o produto.
5. Saber o que testar, registrar e submeter à auditoria.
6. Compreender quem pode corrigir e quem pode publicar.

**Regra final:** o LSD deve impressionar na primeira visita e continuar sendo útil na centésima.
