# LSD — Padrão geral de desenvolvimento de sistemas

**Versão 2.1 | 27/11/2026 | Laboratório de Sistemas e Dados / IFCE Campus Maranguape**

Consulte a [identidade visual atual](IDENTIDADE-VISUAL.md), os [requisitos internos](REQUISITOS-SISTEMAS-INTERNOS.md) e o [manual de segurança](SEGURANCA-E-QUALIDADE.md). Consulte também [Novos sistemas e aplicativos](NOVOS-SISTEMAS-E-APLICATIVOS.md).

Diretriz técnica transversal para aplicações existentes e futuras: portais, sistemas administrativos, educacionais, aplicativos web e APIs. Referência cromática: home oficial https://lsd.maranguape.ifce.edu.br/. Destinatários: desenvolvedores, agentes de IA, revisores e responsáveis técnicos. Documento de desenvolvimento solicitado pelo responsável; não constitui laudo de conformidade ou política institucional homologada.

## 1. Princípios e escopo
- Segurança, privacidade, integridade, acessibilidade e continuidade prevalecem sobre estética e pontuação.
- Para sistemas existentes, a etapa visual permite somente fundos, cores, bordas, sombras, contraste, cores dos ícones existentes, hover, foco e seleção. Preservar layout, posição, dimensões, espaçamento, fontes, componentes, navegação, responsividade, conteúdo e marcas próprias.
- Preservar regras de negócio, dados, cálculos, APIs, autenticação, permissões, IDs/classes funcionais, banco, integrações e stack. Não reescrever nem copiar a hero do portal. Ondas e mascotes isolados podem ser reutilizados mediante aprovação visual, conforme a biblioteca de exemplos.
- Melhorias técnicas em etapa e commits separados. Mudanças estruturais, funcionais ou de segurança que alterem contratos exigem análise e autorização próprias. Sistemas novos podem propor arquitetura e layout adequados ao seu produto, com aprovação e documentação.
- Não introduzir conteúdo fictício, métricas inventadas, dependências supérfluas ou padrões genéricos de interface. Preferir ativos reais e licenciados, componentes existentes e evolução incremental.

## 2. Identidade visual
Tokens de referência definidos em [identidade visual](IDENTIDADE-VISUAL.md).

| Token | HEX | Uso |
|---|---|---|
| --lsd-navy | #111B34 | Cabeçalho, navegação, texto sobre dourado |
| --lsd-background | #F6F4F1 | Fundo claro |
| --lsd-gold | #FFB000 | Destaque, CTA, hover em fundo escuro |
| --lsd-footer | #1A2140 | Rodapé existente |
| --lsd-surface | #FFFFFF | Cards, tabelas, formulários |
| --lsd-text | #1F2933 | Texto principal |
| --lsd-muted | #45536A | Texto secundário |
| --lsd-on-dark | #C4CCDA | Texto e links em fundo escuro |
| --lsd-border | #DCE1E8 | Divisórias decorativas |
| --lsd-control-border | #80899B | Controles, validar contraste |
| --lsd-link | #17447B | Links sobre claro |
| --lsd-blue | #2E5AA7 | Apoio e informação |
| --lsd-blue-light | #86C5FF | Destaque sobre navy |
| --lsd-focus | #3270D2 | Foco em fundo claro |
| --lsd-tint | #E4ECF8 | Superfície informativa |
| --lsd-gold-ink | #694500 | Texto de aviso em fundo claro |

Aplicar tokens por CSS local, mantendo a geometria dos componentes. Header/sidebar navy com branco; seleção navy secundário #243650 e dourado; botão comum navy/branco ou dourado/navy; cards brancos, bordas discretas; links escuros claros com hover dourado. Não usar dourado como texto sobre branco. Preservar verde de sucesso/aprovação, vermelho de erro/reprovação e âmbar de alerta; combinar cor com texto ou ícone. Não remover foco, sublinhado necessário ou CSS de impressão. Montserrat é a fonte do portal, não obrigação de troca nos sistemas existentes. Testar contraste 4,5:1 para texto comum, 3:1 para texto grande e controles/indicadores aplicáveis. Bordas decorativas não substituem contorno perceptível de controles.

## 3. Requisitos de qualidade Q01–Q14
| ID | Requisito | Critério de aceite |
|---|---|---|
| Q01 | Inventário | Classificar rotas, dados, usuários, permissões, públicos e internos; noindex não é segurança. |
| Q02 | SEO | Títulos e descrições únicos, canonical HTTPS real, favicon, OG autorizado, alt, schema.org verdadeiro e 404 com status 404. Somente conteúdo público elegível. |
| Q03 | Indexação | sitemap.xml apenas URLs públicas canônicas 200; robots.txt coerente; permitir leitura de noindex quando necessário. Não criar sitemap artificial para sistemas internos. |
| Q04 | Search Console | Propriedade e método de verificação próprios, origem real, aprovação TI para DNS; enviar sitemap e validar indexação quando aplicável. |
| Q05 | Analytics | Desligado por padrão; ativar apenas em páginas genuinamente públicas, com finalidade e aprovação institucional, propriedade/fluxo segregado. |
| Q06 | Consentimento | Aceite prévio para análise; recusa equivalente, essenciais independentes, preferências reabertas, revogação e teste sem requisições antes do aceite. |
| Q07 | Eventos | Allowlist, payload mínimo, URL sanitizada, sem dados pessoais, tokens, nomes de arquivo ou IDs de usuários; evitar page_view duplicado e coleta automática. |
| Q08 | Desempenho | Medir mobile/desktop, imagens responsivas, lazy abaixo da dobra, LCP prioritário, defer compatível, CSS/fontes eficientes e compressão. |
| Q09 | Cache | Cache longo immutable só recursos versionados; revalidar HTML público; no-store para auth/API sensível/documentos privados. Vary e ETag corretos. |
| Q10 | Acessibilidade | WCAG 2.2 AA como meta, teclado, foco, labels, contraste, zoom, leitor de tela, reduced-motion, erros textuais e teste manual. |
| Q11 | HTTP seguro | HTTPS, redirects, proxy confiável, CSP report-only antes de enforcement, HSTS após homologação, nosniff, frame-ancestors, Referrer-Policy e Permissions-Policy. |
| Q12 | Segurança | Segredos exclusivos, hash de senhas, sessões/JWT, RBAC/objeto, CSRF aplicável, CORS mínimo, rate limit, validação, queries parametrizadas, uploads/downloads protegidos. |
| Q13 | LGPD | Inventário, finalidade, base legal, retenção, direitos, responsáveis, terceiros e incidentes; aprovação institucional; coleta mínima. |
| Q14 | Operação | CI, testes, backup restaurável, health/readiness, logs minimizados, deploy isolado, rollback, dependências auditadas e acesso de máquina mínimo. |

## 4. Aplicabilidade por tipo de sistema
| Requisito | Portal público | Sistema interno | API/serviço |
|---|---|---|---|
| Identidade visual | Sim | Sim, cosmética | Apenas UI própria |
| SEO, sitemap e Search Console | Páginas públicas elegíveis | Não para sistemas exclusivamente internos | Não indexar endpoints |
| GA4/GTM e consentimento | Condicional, opt-in | Não instalar em sistemas exclusivamente internos | Não instalar tags |
| Desempenho | PSI/Lighthouse | Lighthouse local e testes sintéticos | Latência, erros e carga |
| Segurança, LGPD e operação | Sim | Sim | Sim |
| Acessibilidade | Interface completa | Interface completa | Interface/documentação se houver |

Sistemas mistos classificam cada rota, não apenas o domínio. Login, dashboard, dados de alunos, operações financeiras/escolares, relatórios, APIs privadas e anexos restritos não devem ser indexados nem rastreados. Nunca exponha ambientes de homologação ou dados reais a ferramentas externas. Marcar não aplicável com justificativa; não perseguir SEO 100 em páginas privadas.

## 5. Privacidade e integrações externas

A aplicação deve funcionar sem ferramentas de medição opcional. Apenas portais públicos elegíveis podem usar Analytics/GTM mediante finalidade aprovada e consentimento aplicável. Não compartilhar propriedades, IDs, sessões ou cookies entre sistemas. Não medir operações escolares, dados de alunos ou conteúdo administrativo. O desenvolvedor implementa os controles e testes; a liderança/TI integra serviços externos e configura a infraestrutura. Consulte [segurança](SEGURANCA-E-QUALIDADE.md) e o manual específico do portal.

## 6. Engenharia, desempenho e segurança
Metas públicas: desempenho >=90, acessibilidade/boas práticas/SEO elegível >=95; LCP <=2,5s, INP <=200ms (dados reais), CLS <=0,1; FCP <=1,8s, TBT <=200ms, Speed Index <=3,4s. Medir três vezes por dispositivo, comparar medianas com baseline, distinguir laboratório de CrUX. Não prometer nota. Em APIs, definir SLOs de latência p95, taxa de erro e carga conforme capacidade real, sem impor números arbitrários.

WebP/AVIF com srcset/sizes quando adequado, dimensões explícitas, preservar originais e qualidade; não processar uploads privados como assets públicos. Agrupar/minificar sem quebrar cascade; fontes e scripts não bloqueantes; animações respeitam visibilidade e reduced-motion. Versionar assets por hash, validar gzip/brotli, cache/ETag/Vary e 304. Manter fallback e medir custo de CPU/memória.

Headers: validar TLS e redirecionamentos sem loop, confiança no proxy e impactos do HSTS em todas as portas do host. Não ativar includeSubDomains/preload unilateralmente. CSP report-only, inventariar fontes e evoluir para enforcement; COOP/Trusted Types após compatibilidade. Testar autenticação e autorização por objeto, 401/403, CSRF/CORS, uploads, expiração e logs sem segredos. Usar DB separado/não exposto e credenciais próprias; nunca copiar .env, chave pessoal Git, banco real ou tokens para código/memória. Acesso de máquina aprovado, menor privilégio.

## 7. Ciclo de desenvolvimento e homologação
1. Inventário: branch/commit, git status, stack, dependências, rotas, dados, permissões, baseline e screenshots. Identificar responsável, público, risco e requisitos aplicáveis.
2. Visual: branch/commit separado; aplicar somente tema aos sistemas existentes, comparar geometria, estados, mobile/desktop, formulários/tabelas e impressão. Preservar comportamento.
3. Técnico: auditar Q01–Q14; registrar implementado, verificado, pendente, não aplicável ou bloqueado com evidência. Planejar mudanças pequenas e reversíveis; usar skills pertinentes.
4. Testes: suíte original e regressões, fluxos críticos com dados sintéticos, segurança negativa, privacidade, teclado, contraste, zoom, desempenho e capacidade. Nunca inventar teste. Para sistema novo, incluir testes unitários/integração/E2E conforme risco.
5. Operação: backup e restauração verificados, health/readiness, configuração de produção, plano de rollback; preservar volumes, não reiniciar vizinhos ou presumir portas. Publicação por fluxo de revisão autorizado; produção exige aprovação separada.
6. Gate NO-GO: regressão, vazamento, falha de autorização, perda de dados, coleta sem consentimento, alteração estrutural não aprovada, proxy/TLS não homologado ou backup/rollback crítico ausente.
7. Entrega: relatório com commit, arquivos, diff, comandos, resultados, screenshots, riscos, pendências e responsável. Atualizar os documentos afetados conforme o [procedimento de atualização documental](ATUALIZACAO-DA-DOCUMENTACAO.md). O aceite exige revisão da documentação ou justificativa de ausência de impacto; sincronização remota exige autorização. Nenhum agente deve publicar ou implantar por conta própria.

## 8. Aplicação do padrão

- [LSD-SITE](sistemas/LSD-SITE.md): portal público e área autenticada; aplicar SEO somente a conteúdo público.
- [SIENA](sistemas/SIENA.md): sistema operacional interno; preservar regras financeiras e dados escolares.
- SISGECE, Corrige Aí e novos sistemas internos: seguir [requisitos internos](REQUISITOS-SISTEMAS-INTERNOS.md).
- Novos sites, aplicativos móveis, PWA e APIs: seguir [arquitetura e critérios de entrega](NOVOS-SISTEMAS-E-APLICATIVOS.md).
- Atualizações: seguir [manutenção e continuidade](CONTINUIDADE.md), registrar código, testes, documentação e evidências.
