# LSD-SITE: manual de manutenção

Portal do Laboratório de Sistemas e Dados, IFCE Campus Maranguape. Referência: [505549d](https://github.com/LabSisData/LSD-SITE/commit/505549d765944e8e25129eb2bddd4048f03da405). A home divulga o laboratório; o catálogo apresenta projetos e direciona para aplicações; a área autenticada mantém perfis, feed, tarefas, conquistas e administração.

## Arquitetura

| Caminho | Responsabilidade |
|---|---|
| backend/app.py | Flask, rotas, modelos SQLAlchemy, regras existentes |
| backend/security_auth.py, security_throttle.py | Sessões, autorização, proteção contra abuso |
| backend/security_uploads.py, attachment_validation.py, image_quality.py | Validação e proteção de arquivos/imagens |
| backend/password_reset.py | Recuperação de senha |
| backend/project_home_schema.py | Destaques de projetos |
| backend/web_quality.py, home_performance.py | SEO, cabeçalhos, desempenho |
| backend/seasonal_themes.py | Configuração sazonal |
| backend/v3_features.py | Área autenticada e estabilização |
| index.html, projetos.html | Home e catálogo/detalhes |
| dashboard.html, admin-comunicados.html | Área autenticada |
| login.html, entrar-login.html, recuperar-senha.html, redefinir-senha.html | Autenticação |
| privacidade.html, backend/templates/404.html | Privacidade e erro |
| src/css, src/js, src/images | Interface e ativos |
| tools, tests, .github/workflows/tests.yml | Diagnóstico e CI |

Flask serve HTML/CSS/JS na mesma origem. SQLite, uploads e backups persistentes. Preserve app.py, dados, rotas, IDs, modelos e permissões; não reescrever o backend.

## Interface e contratos

Home: styles.css, home.css, responsivo.css; navbar transparente no topo, sólida ao rolar; ondas e robô escondido. O catálogo usa projetos e detalhe por slug/query. Os destaques devem usar logo, nome, resumo, participantes e tags reais. Preserve apresentação da equipe e footer. O SIENA deve respeitar a visibilidade autorizada; cadastro de outro sistema não concede administração do portal. Confirme URLs e portas efetivas antes de mudar links.

Leia [identidade](../IDENTIDADE-VISUAL.md), [galeria](../../assets/README.md), [mascote](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/integracoes/mascote/README.md), [portfólio](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/alteracoes/README_PORTFOLIO_PROJETOS.md), [responsividade](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/alteracoes/README_RESPONSIVIDADE_UIUX.md), [perfis](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/alteracoes/README_PERFIS_MEMBROS.md), [conquistas](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/alteracoes/README_SISTEMA_CONQUISTAS.md).

## Natal

Dashboard > Admin > Aparência e temas sazonais. backend/seasonal_themes.py valida datas MM-DD, neve e animações; app_settings guarda tema_natalino. GET /api/tema-natalino retorna estado visual; GET/PUT /api/admin/tema-natalino exigem autorização, CSRF aplicável e auditoria. src/js/theme-manager.js importa recursos somente quando ativo. Preservar prévia, configuração global, rollback visual e controles sem interferência. [TEMAS-SAZONAIS](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/TEMAS-SAZONAIS.md), [validação](https://github.com/LabSisData/LSD-SITE/blob/505549d765944e8e25129eb2bddd4048f03da405/docs/VALIDACAO-TEMAS-SAZONAIS.md).

## SEO e privacidade

Origem https://lsd.maranguape.ifce.edu.br/. WebSite, Organization e WebPage identificam o Laboratório de Sistemas e Dados, Campus Maranguape, CE. Nome preferencial: LSD — IFCE Maranguape. Home e projetos públicos têm canonical, descrição, OG e sitemap. /robots.txt permite leitura de noindex; /favicon.ico e /src/images/favicon-96.png têm URLs estáveis. Logo para Organization 512×512. SEO_INDEX_ENABLED só habilita indexação após autorização de produção. Login, dashboard, APIs e anexos privados continuam protegidos e noindex.

Analytics/GTM apenas para divulgação pública consentida. Não copiar IDs e eventos a sistemas internos. O banner e src/js/consentimento.js preservam recusa, revogação e preferências. Texto de privacidade depende de aprovação institucional.

Consulte [SEO institucional](https://github.com/LabSisData/LSD-SITE/blob/main/docs/SEO-IDENTIDADE-INSTITUCIONAL.md). Verifique a resposta HTTP, canonical, noindex em páginas privadas, JSON-LD e acesso aos ícones sempre que alterar o HTML público.

## Desenvolvimento

Clone com acesso autorizado e crie branch. Ambiente virtual e banco descartável, sem .env do servidor. Exemplo na raiz:
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export APP_ENV=development
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
export TEST_ROOT="$(mktemp -d)"
export DATABASE_PATH="$TEST_ROOT/lsd.db"
export UPLOAD_FOLDER="$TEST_ROOT/uploads"
export BACKUP_FOLDER="$TEST_ROOT/backups"
export MAIL_BACKEND=console
python -m flask --app backend.app run --host 127.0.0.1 --port 5000
```

Use outro diretório descartável para testes; não executar com dados de membros.
```bash
python -m compileall -q backend tests tools
python -m unittest discover -s tests -q
node --test tests/test_consentimento.cjs tests/test_christmas.cjs tests/test_christmas_v2.cjs tests/test_security_dom.cjs
```
O workflow inclui Chromium (login, CSRF, logout, dashboard, admin, Natal), ClamAV isolado, pip-audit e Lighthouse (mediana de três execuções >=90). Consulte a execução de CI correspondente ao commit em revisão.

## Operação e recuperação

A liderança preserva SQLite, uploads, backups e configuração externa. Validar backup/restore isolado antes de reconstruir imagem. Não apagar contêineres de rollback ou volumes sem autorização. Para diagnóstico, compare git log -1, docker ps, docker logs e HTML/headers públicos via curl, sem imprimir segredos. Confirme se o proxy serve a imagem correta.

Procedimentos: [backup e recuperação](https://github.com/LabSisData/LSD-SITE/blob/main/docs/BANCO_LOCAL_E_BACKUP.md), [pré-deploy](https://github.com/LabSisData/LSD-SITE/blob/main/docs/PRE_DEPLOY.md), [segurança](../SEGURANCA-E-QUALIDADE.md).

Pendências de homologação: isolamento de hostname/cookies, scanner real, CSP privada, restore operacional, textos LGPD e indexação efetiva pelo Google. CI verde não comprova essas verificações.

## Mapa de manutenção por tarefa

| Alteração | Arquivos principais | Preservar / testar |
|---|---|---|
| Home e destaques | index.html, home.css, home.js, project_home_schema.py, app.py | contrato de projetos, navegação, visibilidade, dados reais, mobile |
| Catálogo/detalhe | projetos.html, projetos.css, projetos.js, identidade-interna.css, mascote-interno.js | slug, autorização de documentos, estados vazios, links |
| Cadastro e login | login.html, entrar-login.html, auth.css, auth.js, sessao.js, security_auth.py | validação, perfis, sessão, CSRF, recuperação, logout |
| Perfil e dashboard | dashboard.html, dashboard.css, dashboard-base.js, dashboard.js, editar-perfil-capa.js, v3-dashboard.js | feed, cards, conquistas, notificações, permissões e arquivos |
| Comunicação | admin-comunicados.html, admin-comunicados.js, app.py | acesso administrativo, destinatários e confirmação |
| Tema visual | styles.css, home.css, responsivo.css, identidade-interna.css, theme-manager.js, seasonal_themes.py | tokens, ondas, estado global, modo reduzido e limpeza |
| SEO e privacidade | web_quality.py, home_performance.py, consentimento.js, privacidade.html | respostas HTTP, indexação pública, ausência de dados privados e consentimento |
| Dados, arquivos e recuperação | app.py, security_uploads.py, attachment_validation.py, image_quality.py, tools/ | integridade, referências, autorização, backup e restore |

## Modelos e contratos do servidor

Em backend/app.py, User representa contas; Project e ProjectDocument representam catálogo e documentos; Post, PostComment, PostLike e PostReaction sustentam feed; Card representa tarefas; Notification, UserActivity, UserLogin, Achievement e UserAchievement registram atividades e conquistas; AppSetting guarda configuração; RevokedSession registra sessões revogadas. Não renomear tabelas, apagar colunas ou mudar identificadores sem migração, testes e autorização. APIs de projetos incluem GET /api/projetos, GET /api/projetos/<id>, GET /api/projetos/slug/<slug> e operações administrativas em /api/admin/projetos. Preserve métodos, status, formato JSON e controle de acesso. Confirme demais rotas no código.

## Entrega de uma atualização

1. Identifique a tarefa e o componente responsável. Execute os testes de baseline com banco isolado.
2. Altere em branch própria; separe mudança visual de contrato de API e de migração. Preserve a autorização por objeto, URLs e dados.
3. Execute regressões de login/logout, catálogos, dashboard, downloads, administração e tema conforme impacto. Rode CI e compare Lighthouse da home em condições equivalentes.
4. Atualize este mapa quando criar/mover módulo, rota ou modelo; acrescente comandos de reprodução, configuração necessária, migração e rollback. Inclua capturas sintéticas quando alterar interface.
5. Entregue o PR e os resultados para revisão. A liderança cuida da integração de produção.

## Atualização deste manual

Em cada alteração, revise o mapa de código, as regras e os cuidados afetados. Atualize a referência da revisão somente após conferir o commit integrado. Siga o [procedimento de atualização documental](../ATUALIZACAO-DA-DOCUMENTACAO.md) e use o [modelo de registro](../modelos/ATUALIZACAO-DOCUMENTAL.md) no PR.
