# Documentação oficial — LSD / Laboratório Vivo

Este repositório reúne as especificações de design, funcionalidade, arquitetura, segurança, privacidade, acessibilidade, SEO, testes e publicação do **LSD-SITE** (Laboratório de Sistemas e Dados do IFCE Campus Maranguape).

## Padrão transversal vigente — 25/11/2026

**[LSD — Padrão geral de desenvolvimento de sistemas](docs/LSD-PADRAO-GERAL-DE-SISTEMAS.md)** é a leitura inicial para todos os sistemas do laboratório, existentes e futuros. Define a identidade cromática atual, os requisitos Q01–Q14 e os limites da adequação visual. Em caso de conflito com orientações antigas de aparência ou qualidade transversal, prevalece o novo padrão. Não autoriza reescrita, publicação ou deploy de aplicações.

## Documento específico do portal (histórico)

📘 **[LSD 2.0 — Especificação-Mestre de Produto, Design e Engenharia](docs/LSD-2.0-ESPECIFICACAO-MESTRE.md)**

Este é o documento de referência para **todas as páginas** e para qualquer pessoa ou agente que trabalhe no LSD-SITE.

Ele inclui:
- Visão do produto e diferença entre experiência pública, Project Hub e Workspace.
- Padrões visuais: cores, tipografia, layout, componentes e comportamento responsivo.
- Regras página a página: início, projetos, detalhes, equipe, autenticação, dashboard, administração, 404 e páginas legais.
- Especificação do Lince 3D e suas animações com fallback acessível.
- Mapa da arquitetura existente no repositório principal e contratos de integração.
- Requisitos de backend, privacidade/LGPD, proteção de dados, direitos de imagens e governança institucional.
- SEO e indexação: metadados, canonical, Open Graph, sitemap, robots, schema.org e Google Search Console.
- Analytics e eventos, consentimento, segurança HTTP, testes, auditoria e critérios de publicação.
- Responsabilidades dos três agentes e o fluxo de desenvolvimento com **continue**.

## Repositórios e ambiente

- **Código-fonte:** [LabSisData/LSD-SITE](https://github.com/LabSisData/LSD-SITE) (acesso conforme permissões).
- **Site:** https://lsd.maranguape.ifce.edu.br/
- **Documentação:** este repositório, LabSisData/documentacao.

## Como usar a documentação

1. **Antes de alterar uma página**, leia a especificação-mestre e identifique o padrão geral e o blueprint da página.
2. Confirme o código real e o estado da branch, pois a especificação registra tanto funcionalidades existentes quanto propostas futuras.
3. Implemente mudanças pequenas, mantenha a stack existente por padrão e não quebre autenticação, portfólio, dashboard ou dados.
4. Execute os testes e a auditoria de acessibilidade/privacidade/segurança aplicáveis.
5. Publique por **branch + pull request**, nunca por alteração automática de produção.

## Convenções de status

- **Confirmado na base consultada:** observado na branch `main` do repositório de código durante a elaboração.
- **Norma de desenvolvimento:** decisão aprovada para novas implementações.
- **Proposto / pendente:** ainda exige implementação ou confirmação.
- **Validação institucional:** exige dados, autorização ou aprovação do responsável pelo laboratório/IFCE.

> **Atenção:** este repositório é um guia de implementação, não um laudo de conformidade legal nem uma declaração de que todas as funcionalidades já estão em produção. A documentação deve ser atualizada junto às mudanças aprovadas.

## Manutenção

Para mudanças substanciais no padrão visual, segurança, arquitetura ou comportamento das páginas, atualize o documento-mestre no mesmo ciclo de revisão do código. Mudanças que contrariem uma decisão existente devem explicar a motivação, o impacto e como foram validadas.

**Versão inicial:** 1.0 — 15/11/2026.
