# Requisitos para sistemas internos

Aplicável à SIENA, SISGECE e Corrige Aí. Obrigatório é condição de aceite do desenvolvimento; recomendado é uma melhoria desejável. Justifique a não aplicação conforme a tecnologia e os dados. DNS, proxy, TLS institucional, credenciais de produção, Search Console e implantação ficam com a liderança/TI.

## Segurança e privacidade

| Requisito | Prioridade |
|---|---|
| Autenticação segura, hash de senha e gerenciamento de sessão | Obrigatório |
| Controle de acesso por perfil e por objeto no backend | Obrigatório |
| Proteção contra SQL injection, XSS, CSRF aplicável e IDOR | Obrigatório |
| CSP e cabeçalhos de segurança HTTP | Obrigatório |
| Rate limiting, validação, proteção de arquivos e dados sensíveis | Obrigatório |
| Credenciais em ambiente; auditoria de dependências | Obrigatório |
| 2FA em contas privilegiadas | Recomendado |
| Proteção de dados pessoais, acadêmicos e financeiros | Obrigatório |
| Impedir indexação privada; X-Robots-Tag: noindex, nofollow | Obrigatório |
| Minimização, política de privacidade específica submetida à aprovação | Obrigatório |
| Termos de uso | Recomendado |
| Consentimento para coleta opcional, quando aplicável | Obrigatório |

Não instalar sitemap, Search Console, GA4, GTM, GEO ou tags de divulgação em aplicações exclusivamente internas. Não criar banner só porque existe cookie essencial. Robots.txt é opcional: permitir leitura de noindex quando necessário para remover URLs conhecidas, sem expor conteúdo privado. Disallow sozinho não remove URLs. A proteção dos dados depende de autenticação e autorização.

## Desempenho e interface

| Requisito | Prioridade |
|---|---|
| Otimizar imagens, JavaScript, CSS e consultas | Obrigatório |
| Cache de recursos estáticos; no-store para dados sensíveis | Obrigatório |
| WebP adequado, lazy loading, paginação | Recomendado |
| Lighthouse local >=90, LCP <=2,5s, INP <=200ms, CLS <=0,1 | Recomendado |
| Paleta LSD e identidade visual própria | Obrigatório |
| Favicon PNG quadrado 96×96 em todas as páginas | Obrigatório |
| ICO, Apple Touch Icon, logo 512×512 | Recomendado |
| Títulos individuais e identificação LSD/IFCE Campus Maranguape | Obrigatório |
| Responsividade, acessibilidade, consistência visual | Obrigatório |
| Feedback de operações e estados de carregamento, erro e sucesso | Obrigatório |
| Respeitar prefers-reduced-motion | Obrigatório |
| 404 personalizada com status 404 | Recomendado |
| Animações funcionais e temas sazonais no Admin | Recomendado |

## Dados, testes e documentação

| Requisito | Prioridade |
|---|---|
| Integridade, transações, migrações controladas, tratamento de exceções | Obrigatório |
| Mecanismo de backups automáticos, restore e rollback documentados | Obrigatório |
| Logs de auditoria | Obrigatório |
| Health check e monitoramento de erros | Recomendado |
| Testes unitários, integração, segurança, autorização e regressão | Obrigatório |
| Validação de sintaxe, responsividade e GitHub Actions | Obrigatório |
| Playwright nos fluxos críticos | Recomendado |
| Código organizado e documentação técnica atualizada | Obrigatório |

O membro implementa e testa os mecanismos em ambiente descartável; a liderança autoriza ou executa a integração de infraestrutura. Preserve regras de negócio, banco, rotas, permissões, layout operacional e funcionalidades. Consulte [identidade](IDENTIDADE-VISUAL.md), [segurança](SEGURANCA-E-QUALIDADE.md) e [continuidade](CONTINUIDADE.md).
