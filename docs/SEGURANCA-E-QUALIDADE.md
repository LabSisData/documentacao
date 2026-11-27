# Segurança, privacidade e qualidade

O manual complementa Q01–Q14. Não equivale a laudo de conformidade legal.

| Controle | Implementação e teste de aceite |
|---|---|
| Autenticação | Hash de senha, segredo exclusivo, rate limit, mensagens sem enumeração; testar login correto/incorreto, recuperação e expiração |
| Sessões | HttpOnly, Secure em HTTPS, SameSite adequado, revogação; testar logout, token expirado, sessão antiga |
| Autorização | Validar perfil e objeto em cada rota; testar outro proprietário, usuário comum, conta inativa e URL direta |
| CSRF | Token e origem nas escritas autenticadas por cookie; testar POST/PUT/DELETE sem token |
| XSS/SQL injection | Template com escape, DOM seguro, queries parametrizadas; testar HTML, identificadores e dados inválidos |
| Arquivos | Tipo real, tamanho, nome controlado, path traversal bloqueado, scanner quando aplicável; testar arquivo inválido e acesso cruzado |
| HTTP | CSP progressiva, nosniff, frame-ancestors, Referrer-Policy, Permissions-Policy, HSTS após homologação; testar compatibilidade |
| Dados | Transações, integridade, concorrência, idempotência, auditoria; testar repetição, falha intermediária, corrida |
| Dependências | Segredos em ambiente, pins/lock e auditoria CI; revisar vulnerabilidades e regressão |
| Operação | Backup restaurável, health/readiness, logs mínimos, rollback; testar restore isolado |

Não desabilite CSRF, CSP, autorização ou teste para fazer o CI passar. Identifique se a falha é da aplicação, do ambiente ou de um contrato de teste antigo.

## Host compartilhado

Cookies não são isolados por porta TCP. Sistemas no mesmo hostname podem receber cookies uns dos outros. Preferir hostnames separados com HTTPS, cookies host-only, segredos próprios e CORS mínimo. A migração de cookies do LSD-SITE em produção depende de isolamento homologado (LSD_BROWSER_COOKIE_SESSIONS). Validar proxy confiável e X-Forwarded-*; não abrir banco ao público, nem reiniciar vizinhos.

## Dados e LGPD

Inventariar rotas, finalidade, acesso, retenção, exclusão, direitos, terceiros e incidentes com a instituição. Nunca publicar .env, bancos, documentos restritos, fotos privadas, matrículas ou credenciais, mesmo temporariamente. Logs e capturas não devem expor dados pessoais. Minimize a coleta.

SIENA contém módulos com dados de alunos, saúde e biometria. A presença no código não é autorização de uso com estudantes. Qualquer processamento biométrico exige avaliação institucional de necessidade, proporcionalidade, base legal, melhor interesse de menores, retenção e segurança. Preservar atendimento manual, sem exigir câmera. Não arquivar referências faciais reais nem dados de saúde no acervo. Não ampliar permissões para simplificar a interface.

## Indexação, consentimento e métricas

Portal público: canonical, Organization, WebSite, sitemap de páginas públicas, favicon, Search Console. Internos: autenticação e noindex; robots opcional e coerente; sem GA4/GTM/sitemap interno. Cookie essencial não exige banner automático. Coleta opcional só conforme finalidade aprovada e consentimento quando aplicável. Não rastrear alunos nem operações internas.

## Evidências e divisão de trabalho

Membro implementa e testa controles com dados sintéticos. Liderança/TI aprova infraestrutura, segredos, retenção, integrações externas, operação e implantação. Registre commit, comandos, resultados, risco, pendências e rollback. CI verde não comprova homologação de produção. Regressão, perda de dados, falha de autorização ou ausência de restore crítico impede liberação.
