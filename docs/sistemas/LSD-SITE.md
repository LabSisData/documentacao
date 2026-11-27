# LSD-SITE: manual de manutenção

Portal do Laboratório de Sistemas e Dados, IFCE Campus Maranguape. Referência: [9953c69](https://github.com/LabSisData/LSD-SITE/commit/9953c699feb2c16e96621c9eb01e8bd159c7fd1f). A home divulga o laboratório; o catálogo apresenta projetos e direciona para aplicações; a área autenticada mantém perfis, feed, tarefas, conquistas e administração.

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

Leia [identidade](../IDENTIDADE-VISUAL.md), [galeria](../../assets/README.md), [mascote](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/integracoes/mascote/README.md), [portfólio](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/alteracoes/README_PORTFOLIO_PROJETOS.md), [responsividade](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/alteracoes/README_RESPONSIVIDADE_UIUX.md), [perfis](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/alteracoes/README_PERFIS_MEMBROS.md), [conquistas](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/alteracoes/README_SISTEMA_CONQUISTAS.md).

## Natal

Dashboard > Admin > Aparência e temas sazonais. backend/seasonal_themes.py valida datas MM-DD, neve e animações; app_settings guarda tema_natalino. GET /api/tema-natalino retorna estado visual; GET/PUT /api/admin/tema-natalino exigem autorização, CSRF aplicável e auditoria. src/js/theme-manager.js importa recursos somente quando ativo. Preservar prévia, configuração global, rollback visual e controles sem interferência. [TEMAS-SAZONAIS](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/TEMAS-SAZONAIS.md), [validação](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/VALIDACAO-TEMAS-SAZONAIS.md).

## SEO e privacidade

Origem https://lsd.maranguape.ifce.edu.br/. WebSite, Organization e WebPage identificam o Laboratório de Sistemas e Dados, Campus Maranguape, CE. Nome preferencial: LSD — IFCE Maranguape. Home e projetos públicos têm canonical, descrição, OG e sitemap. /robots.txt permite leitura de noindex; /favicon.ico e /src/images/favicon-96.png têm URLs estáveis. Logo para Organization 512×512. SEO_INDEX_ENABLED só habilita indexação após autorização de produção. Login, dashboard, APIs e anexos privados continuam protegidos e noindex.

Analytics/GTM apenas para divulgação pública consentida. Não copiar IDs e eventos a sistemas internos. O banner e src/js/consentimento.js preservam recusa, revogação e preferências. Texto de privacidade depende de aprovação institucional.

Evidência de 26/11: os favicons retornaram HTTP 200, robots permitiu rastreamento, home retornou index,follow, canonical e três nós JSON-LD. Teste em tempo real do Search Console indicou URL disponível. Isso não garante que o Google já adotou favicon/nome nem inclusão em respostas de IA. [SEO-IDENTIDADE-INSTITUCIONAL](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEO-IDENTIDADE-INSTITUCIONAL.md).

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
O workflow inclui Chromium (login, CSRF, logout, dashboard, admin, Natal), ClamAV isolado, pip-audit e Lighthouse (mediana de três execuções >=90). [Run 45883208073](https://github.com/LabSisData/LSD-SITE/actions/runs/45883208073) aprovado na revisão de referência. Não extrapolar nota para outras telas.

## Operação e recuperação

A liderança preserva SQLite, uploads, backups e configuração externa. Validar backup/restore isolado antes de reconstruir imagem. Não apagar contêineres de rollback ou volumes sem autorização. Para diagnóstico, compare git log -1, docker ps, docker logs e HTML/headers públicos via curl, sem imprimir segredos. Confirme se o proxy serve a imagem correta.

Procedimentos: [BANCO_LOCAL_E_BACKUP](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/BANCO_LOCAL_E_BACKUP.md), [PRE_DEPLOY](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/PRE_DEPLOY.md), [segurança etapas 1](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPA-1.md), [2](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPA-2.md), [3](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPA-3.md), [4](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPA-4.md), [5–7](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPAS-5-7.md), [8–9](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPAS-8-9.md), [10–15](https://github.com/LabSisData/LSD-SITE/blob/9953c699feb2c16e96621c9eb01e8bd159c7fd1f/docs/SEGURANCA-ETAPAS-10-15.md). Documentos PythonAnywhere são históricos/alternativos, não descrição do servidor atual.

Pendências de homologação: isolamento de hostname/cookies, scanner real, CSP privada, restore operacional, textos LGPD e indexação efetiva pelo Google. CI verde não comprova essas verificações.
